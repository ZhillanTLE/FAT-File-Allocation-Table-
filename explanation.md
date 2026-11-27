# PA4: File Allocation Table (FAT)

Our method is FAT. Think of it as a table of contents at the front of the disk.
Every block on the disk gets one line in the table, and that line says which
block of the file comes next. Linked allocation stores that "next" pointer
inside each data block. FAT moves all those pointers into one table instead.

We built and ran everything in an Ubuntu 24.04 container with
`gcc -Wall -Wextra -std=c11`. It builds with no warnings, and valgrind found
no errors and no leaks. All numbers below come from `sample_output.txt`.

## How our code works

**`fs_allocate()`** makes the table the first time it is called (it takes
blocks 0 to 3), then gives the file any free blocks, wherever they are. We only
remember where the file starts (`head`).

```c
if (alloc_fat(d) < 0 || alloc_data(d, f, nblocks) != 0)
    return -1;
f->head = f->data[0];
return 0;
```

**`fs_map()`** finds block k of a file by following the chain from the start.
Each step needs one line of the table to know where to go next. One table block
holds 16 lines, so we only read a table block when we need a different one from
the last one we read. At the end we read the data block itself.

```c
int block = f->head;
int last_read = -1;

for (int i = 0; i < logical; i++) {
    int table = fat_block_for(d, block);
    if (table != last_read) {
        disk_read(d, table);
        last_read = table;
    }
    block = f->data[i + 1];
}
return disk_read(d, block);
```

This is the File-Allocation Table slide in ch14 (under Linked Allocation),
which calls it "much like a linked list, but faster on disk and cacheable".

**`print_topic_extra()`** shows what the table costs (4 blocks, 6.2% of the
disk) and, for each file, how many reads the first and last block take next to
what linked allocation would need. On w3-big, the last block of a 20 block file
takes 3 reads with FAT and 20 with linked allocation.

## Manual check (w1-basic, file A)

The table is at blocks 0 to 3 and file A is at blocks 4 to 11. The table lines
for blocks 0 to 15 are all in table block 0.

```
Reaching logical block 0 of A:
  read block 4    because it is the first block, and we already know where it is
  total 1 access

Reaching logical block 7 of A:
  read block 0    because the "next" lines for blocks 4 to 10 are all in table block 0
                  (we read it once and use it for all 7 steps)
  read block 11   because that is the data we want
  total 2 accesses
```

The program shows the same: A has 1 access for its first block and 2 for its
last. Linked allocation would need 8 for block 7.

## Addressing limit

FAT has no file size limit of its own, so `fs_max_file_blocks()` returns -1.
The table has a line for every block on the disk, so a file can use as many
blocks as the disk has.

| geometry | lines per table block | table size for 64 blocks |
|---|---|---|
| default (64 byte blocks, 4 byte pointers) | 64 / 4 = 16 | 64 / 16 = 4 blocks (6.2%) |
| ch14 (4096 byte blocks, 4 byte pointers) | 4096 / 4 = 1024 | 1 block (1.6%) |

ch14 does not give a size limit for FAT like it does for two level indexing
(4 GB) or UFS (about 4 TB), because FAT has no index that can run out. What
grows instead is the table itself, and it takes space before any file exists.

## FAT compared with contiguous allocation

| workload | files placed (contig / FAT) | reads, contiguous | reads, FAT | reads, linked | reads per block (contig / FAT) |
|---|---|---|---|---|---|
| w1-basic | 3 / 3 | 25 | 47 | 129 | 1.00 / 1.88 |
| w2-frag | 4 / 5 | 42 | 122 | 321 | 1.00 / 2.26 |
| w3-big | 3 / 3 | 44 | 103 | 430 | 1.00 / 2.34 |
| w4-many | 10 / 10 | 30 | 51 | 60 | 1.00 / 1.70 |
| w5-edge | 5 / 5 | 37 | 82 | 294 | 1.00 / 2.22 |

**What FAT does better.** It can use any free block, so gaps left by deleted
files are never wasted. On w2-frag, after B and D are deleted, the free space
is split into pieces. Contiguous allocation needs 12 blocks in a row for G,
cannot find them, and fails. FAT stores all 5 files, splitting F and G across
the gaps. On w5-edge, TINY even reuses the single block that Y left behind.

**What FAT does worse.** Every block after the first needs at least one extra
read from the table, so on w1-basic FAT needs 47 reads where contiguous needs
25. When a file's chain crosses into another table block, it costs one more
read (that is why F10 on w4-many costs 3 for its last block instead of 2). The
table also takes 4 of the 64 blocks before any file exists, and it is never
freed. Real systems fix the extra reads by keeping the whole table in memory.

**Biggest difference.** Against contiguous, w2-frag matters most because FAT
stores a file that contiguous cannot store at all. In reads per block, w3-big is
FAT's worst case (2.34 against 1.00) because its long files cross table block
boundaries. Against linked allocation, w3-big is FAT's biggest win, 103 against
430. Linked allocation has to read every block along the way, while FAT finds
up to 16 "next" pointers in each table block it reads. On w4-many the files are
so short that FAT saves very little over linked (51 against 60).

**Are the totals comparable?** On w1, w3, w4 and w5, yes: both methods stored
the same files. On w2-frag, no. FAT stored 5 files and contiguous only 4, so
contiguous's 42 reads never included G at all. The fair comparison is reads
per block: 1.00 for contiguous and 2.26 for FAT.

## Part 1: iolab

We ran it twice: once on a normal Linux folder and once on a Windows folder
shared into the container.

**4. Four ways to write the same 256 KiB (Linux folder):**

| method | time | real write() calls |
|---|---|---|
| fputc, default buffer | 2.28 ms | about 32 |
| fputc, 64 KiB buffer | 2.10 ms | about 4 |
| write() one byte at a time | 536.54 ms | 262,144 |
| write() 64 KiB at a time | 1.56 ms | 4 |

Every system call has a fixed cost to enter and leave the kernel, no matter how
many bytes it carries. Writing one byte per call pays that cost 262,144 times.
Writing 64 KiB per call pays it 4 times. Buffering fixes this by collecting
small writes and sending them in one call. This is buffering in the kernel I/O
subsystem (W0809 slide 54) and the advice to make fewer, larger transfers
(slide 63).

**5. Cost per system call.** On the Linux folder one write() cost about
2 µs and there was no warning. On the Windows folder it cost about 863 µs, and
iolab printed its warning and cut the test size to 2 KiB. The reason is that
each call on the Windows folder has to travel out of Linux to Windows and back.
The big 64 KiB write barely changed, but the one byte writes got far slower.
This shows that the cost of I/O is mostly in each request, not in the bytes.

**6. Sparse file.** It reports a size of 8,388,608 bytes (8 MiB) but only uses
8 blocks of 512 bytes (4 KiB). That works because a file is a map from its own
block numbers to disk blocks. Only the last block was ever written, so it is
the only one with a real disk block. The rest are holes, and reading a hole
just gives zeros. (On the Windows folder the same file used the full 8 MiB,
because that file system does not keep holes.) Part 3 is the same idea:
`fs_map()` is that map from a file's block number to a disk block.

**7. Hard link and symbolic link:**

| file | inode | links |
|---|---|---|
| original | 160215 | 2 |
| hard link | 160215 | 2 |
| symbolic link | 160217 | 1 (size 13 bytes) |

A hard link is just a second name for the same file, so it has the same inode
and the link count goes up to 2. A symbolic link is a separate tiny file that
only holds the path to the original (13 bytes is the length of
`iolab-out.dat`). If the original is deleted, the hard link still works because
the file stays until its last name is gone. The symbolic link breaks, because
the path it points to no longer exists.

## Part 2: disksched

**8. Does it match the slides?** Yes.

* ex1 (head at 53): FCFS 640, SSTF 236, SCAN going down 236, C-SCAN going up
  382. These match slides 14 to 17.
* ex2 (head at 80, moving down): FCFS 810, SSTF 219, SCAN 255, LOOK 219,
  C-SCAN 368 (169 without the jump back), C-LOOK 284 (127 without the jump
  back). These match slides 20 to 22.

**9a. Why SSTF and LOOK both get 219 on ex2.** SSTF always goes to the closest
request. From 80, the closest is 64, then 42, 32 and 18, all going down. From 18
the closest is 110, then 145, 150 and 175. That happens to be exactly the path
LOOK takes, so they tie. They split apart when the closest request is in the
opposite direction. ex1 shows this: from 53, SSTF goes up to 65 instead of down
to 37, and ends up with 236 while LOOK going down gets 208.

**9b. Why C-SCAN and C-LOOK are shown twice.** After reaching one end, these
two jump back to the other end without serving anything on the way. On ex2
that jump is 199 cylinders for C-SCAN (368 minus 169) and 157 for C-LOOK (284
minus 127). Some textbooks skip it because the jump serves no request, and
others count it because the arm still really moves. To predict real
performance we would use the numbers with the jump (368 and 284), since that
time is actually spent.

## Who did what

| Name | NPM | Part |
|---|---|---|
| Zhillan Baniaksa | 2506637174 | Set up the starter kit and the repo, captured the full run (`sample_output.txt` and `fs_report.csv`), and wrote this explanation |
| Maglio Razzy Effendy | 2506553616 | Wrote the FAT code in `fssim.c`: `fs_allocate()`, `fs_map()`, `fs_max_file_blocks()` and `print_topic_extra()` |
