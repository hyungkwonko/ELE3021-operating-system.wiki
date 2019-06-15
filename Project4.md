# [](#header-1)<span style="color:#088A08"> *Operating System Project4: File System :file_folder:* </span>

## *Design Goal 🥅*
The goal of this project is to expand the maximum size of a file and implement the sync system call in xv6.

<br><br><br>

## *The First Milestone: Expand the maximum size of a file :green_book:*

### a) inode in xv6
There are two types of inodes in xv6, in memory inode(`inode`), and on disk inode(`dinode`). 

1. On-disk data structure: Contains a file’s size and list of data block numbers.
```c
struct dinode {
  short type; // free(0)/ file/ directory/ special file(device)
  short major;
  short minor;
  short nlink; // the number of directory entries that refer to this inode
  uint size; // the number of bytes of content in the file
  uint addrs[NDIRECT+1]; // an array of block numbers of the file
};
```

2. In-memory inode: Contains a copy of the on-disk inode with extra information. As we can see, additional infos like dev, inum ref, lock flags are included in in-memory inode. Others are the exact copy from on-disk inode.
```c
struct inode {
  uint dev; // device number
  uint inum; // n-th inode on the disk
  int ref; // the number of pointers referring to the in-memory inode
  struct sleeplock lock;
  int flags; // invalid (0) / valid (I_VALID)
  (...) // from below = copies
};
```


<br>

### b) Design for Milestone 1
![img1](https://user-images.githubusercontent.com/37931902/59430129-67032a80-8e1c-11e9-9b49-a254e785ba94.png)
The design followed the above image in the homework assignment. With this detail, `bmap` and `itrunc` were modified to be able to accommodate and release bigger files in a single inode. In the current xv6 version, only direct and indirect blocks are implemented. Therefore, two direct blocks were changed to doubly indirect block and triple indirect block respectively.

![img3](https://user-images.githubusercontent.com/37931902/59443882-c458a500-8e37-11e9-9932-20d389b15982.png)
- An example when `bn` = 10 + 128 + **130**.

![img4](https://user-images.githubusercontent.com/37931902/59443879-c3277800-8e37-11e9-82ff-2e3ccc1e8802.png)
- An example when `bn` = 10 + 128 + 128*128 + **2,000,000**.


<br><br><br>


## *The Second Milestone: Implement the sync system call :green_book:*
### a) Current system in xv6
The commit of xv6 starts when a thread records all the data blocks in the transaction, and the other threads are not in the middle of a commit. Xv6 says that it write a few blocks at a time to avoid exceeding the maximum log transaction size, including i-node, indirect block, allocation blocks, and 2 blocks of slop for non-aligned writes.

```c
void
end_op(void)
{
  (...)
  if(log.outstanding == 0){
  do_commit = 1;
  log.committing = 1;
  }
```
- if the flag `do_commit` is set,

```c
  (...)
  if(do_commit){
  commit();
  (...)
  }
}
```
- commit begins.

```c
static void
commit()
{
  if (log.lh.n > 0) {
  write_log(); // Write modified blocks from cache to log
  write_head(); // Write header to disk -- the real commit
  install_trans(); // Now install writes to home locations
  log.lh.n = 0;
  write_head(); // Erase the transaction from the log
}
```
- Everything is written to the disk level. We need to modify this part.

<br>

### b) Design for Milestone 2
![img5](https://user-images.githubusercontent.com/37931902/59549939-cdfd1c80-8f9f-11e9-9e26-df4e7ef26de6.png)

#### begin_op()
Originally, it checks some status of log region before logging starts. **It should also check that the log header's n is full or not.**

<br>

#### end_op()
In `end_op()`, it always write to the disk region if do_commit flag is set. There should be another flag to check whether the log region is full so it can call `sync()` system call.

```c
if(do_commit){
  // call commit w/o holding locks, since not allowed
  // to sleep with locks.
  commit();
  acquire(&log.lock);
  log.committing = 0;
  wakeup(&log);
  release(&log.lock);
}
```


<br><br><br>


## *Implementation :secret:*
Some parameters in several files in xv6 are changed to implement doubly indirect and triple indirect blocks. Tips in the homework document were useful. Also, the test program, `test_hugefile.c` was registered the same way as before. 

<br>

### Basic implementation: Milestone 1

#### fs.h
```c
#define XDIRECT 12 //** original NDIRECT
#define NDIRECT (XDIRECT-2)
#define NINDIRECT (BSIZE / sizeof(uint))  //128 = 128*512B/1024 = 64KB
#define NDINDIRECT (NINDIRECT*NINDIRECT)  //128*128 = ...       = 8MB
#define NTINDIRECT (NDINDIRECT*NINDIRECT) //128*128*128 = ...   = 1GB
#define MAXFILE (NDIRECT + NINDIRECT + NDINDIRECT + NTINDIRECT) // sum
```
- In this file system, a single inode can hold up to more than 1GB.

```c
38:
uint addrs[XDIRECT+1]; //** XDIRECT = 12
```

<br>

#### param.h
```c
#define FSSIZE 40000
```
- The parameter `FSSIZE` was changed from 1000 to 40000 to allow bigger files.

<br>

#### file.h
```c
25:
uint addrs[XDIRECT+1]; //** XDIRECT = 12
```

<br>

### Core implementation: Milestone 1

#### fs.c - bmap
```c
  uint *a2, a_idx, a2_idx;
  struct buf *bp2;
```
- These variables are declared only when needed. Since it returns if `bn` < `NINDIRECT`, it will never be used in that case.

```c
  if(bn < NDINDIRECT){
    if((addr = ip->addrs[NDIRECT+1]) == 0)
      ip->addrs[NDIRECT+1] = addr = balloc(ip->dev); 
    
    // ** read first indirect block
    bp = bread(ip->dev, addr);
    a = (uint*) bp->data; //** make it as integer pointer
    a_idx = bn / NINDIRECT;
```
- If bn = 10 + 128 + **130**, 130 / 128 = 1. Therefore, the second block in the first indirect level will be used since the index starts from 0.

```c
    if((addr = a[a_idx]) == 0){
      a[a_idx] = addr = balloc(ip->dev);
      log_write(bp);
    }
    // ** read data block
    bp2 = bread(ip->dev, addr);
    a2 = (uint*) bp2->data;
    a2_idx = bn % NINDIRECT;
```
- If bn = 10 + 128 + **130**, 130 % 128 = 2. Therefore, the third block in the second level will be used with the same reason as above.

```c    
    if((addr = a2[a2_idx]) == 0){
      a2[a2_idx] = addr = balloc(ip->dev);
      log_write(bp2);
    }
    brelse(bp2);
    brelse(bp);
    return addr;
  }
```
- The releasing order of buffer should be kept I believe. But no error occured when I changed it. (I think it is strange,,,)

```c
  bn -= NDINDIRECT;
  // ** variables are declared only if required
  uint *a3, a3_idx;
  struct buf *bp3;
```
- More variables are added.

```c
  if(bn < NTINDIRECT){
    if((addr = ip->addrs[NDIRECT+2]) == 0)
      ip->addrs[NDIRECT+2] = addr = balloc(ip->dev);
    // ** read first indirect block
    bp = bread(ip->dev, addr);
    a = (uint*) bp->data;
    a_idx = bn / NDINDIRECT; // ** bn / 16348(128*128)
    if((addr = a[a_idx]) == 0){
      a[a_idx] = addr = balloc(ip->dev);
      log_write(bp);
    }
```
- If bn = 10 + 128 + 128*128 + **2,000,000**, 2000000 / 16348 = 122. So the 123rd block in the first indirect level will be used.

```c
    // ** read second indirect block
    bp2 = bread(ip->dev, addr);
    a2 = (uint*) bp2->data;
    a2_idx = (bn % NDINDIRECT) / NINDIRECT; // ** bn % 16348 / 128
    if((addr = a2[a2_idx]) == 0){
      a2[a2_idx] = addr = balloc(ip->dev);
      log_write(bp2);
    }
```
- If bn = 10 + 128 + 128*128 + **2,000,000**, (2000000 % 16348) / 128 = 43. So the 44th block in the second indirect level will be used.

```c
    // ** read data block 
    bp3 = bread(ip->dev, addr);
    a3 = (uint*) bp3->data;
    a3_idx = (bn % NDINDIRECT) % NINDIRECT; // ** (bn % 16348) % 128
```
- If bn = 10 + 128 + 128*128 + **2,000,000**, (2000000 % 16348) % 128 = 40. So the 41st block in the third indirect level will be used.

```c
    brelse(bp3);
    brelse(bp2);
    brelse(bp);
    return addr;
  }
  panic("bmap: out of range");
```
- The system gets paniced if it goes beyond the implemented limitation.

<br>

#### fs.c - itrunc
```c
  int i, j, k;
  struct buf *bp, *bp2, *bp3;
  uint *a, *a2, *a3;
```
- Variables are added at first.

```c  
  for(i = 0; i < NDIRECT; i++){
    if(ip->addrs[i]){
      bfree(ip->dev, ip->addrs[i]);
      ip->addrs[i] = 0;
    }
  }
```
- Free direct blocks first, only if they are being used.

```c
  // ** first indirect
  if(ip->addrs[NDIRECT]){
    bp = bread(ip->dev, ip->addrs[NDIRECT]);
    a = (uint*)bp->data;
    for(j = 0; j < NINDIRECT; j++){
      if(a[j]) {
        bfree(ip->dev, a[j]);
        a[j] = 0;
      }
    }
    brelse(bp);
    bp = 0;
    bfree(ip->dev, ip->addrs[NDIRECT]);
    ip->addrs[NDIRECT] = 0;
  }
```
- Next, free singly indirect blocks , only if they are being used.

```c
  // ** second indirect
  if(ip->addrs[NDIRECT+1]){ // ** if it is being used
    bp = bread(ip->dev, ip->addrs[NDIRECT+1]);
    a = (uint*)bp->data;
    for(i = 0; i < NINDIRECT; i++){
      if(a[i]){ // ** if it is being used
        bp2 = bread(ip->dev, a[i]);
        a2 = (uint*)bp2->data;
        for(j = 0; j < NINDIRECT; j++){
          if(a2[j]){ // ** if it is being used
            bfree(ip->dev, a2[j]); // ** free second indirect block
            a2[j] = 0; // ** clean up
          }
        }
        brelse(bp2);
        bfree(ip->dev, a[i]); // ** free first indirect block
        a[i] = 0; // ** clean up
      }
    }
    brelse(bp);
    bp = 0; // ** clean up
    bfree(ip->dev, ip->addrs[NDIRECT+1]); // ** free block
    ip->addrs[NDIRECT+1] = 0; // ** clean up
  }
```
- Likewise, free doubly indirect blocks , only if they are being used.

```c  
  // ** third indirect
  if(ip->addrs[NDIRECT+2]){
    bp = bread(ip->dev, ip->addrs[NDIRECT+2]);
    a = (uint*)bp->data;
    for(i = 0; i < NINDIRECT; i++){
      if(a[i]){
        bp2 = bread(ip->dev, a[i]);
        a2 = (uint*)bp2->data;
        for(j = 0; j < NINDIRECT; j++){
          if(a2[j]){
            bp3 = bread(ip->dev, a2[j]);
            a3 = (uint*)bp3->data;
            for(k = 0; k < NINDIRECT; k++){
              if(a3[k]){
                bfree(ip->dev, a3[k]); // ** free third indirect
                a3[k] = 0; // ** clean up
              }
            }
            brelse(bp3);
            bfree(ip->dev, a2[j]); // ** free second indirect
            a2[j] = 0; // ** clean up
          }
        }
        brelse(bp2);
        bfree(ip->dev, a[i]); // ** free first indirect 
        a[i] = 0; // ** clean up
      }
    }
    brelse(bp);
    bfree(ip->dev, ip->addrs[NDIRECT+2]);
    ip->addrs[NDIRECT+2] = 0;
  }
```
- Likewise, free triple indirect blocks , only if they are being used.

```c  
  ip->size = 0;
  iupdate(ip); // ** update inode
```
- Update inode and end the truncation.

<br>

### Basic implementation: Milestone 2
For implementation, we need to take care of 6 files:

1. `defs.h` - define functions
```c
int sync(void);
```

2. `syscall.h` - define new system calls
```c
#define SYS_sync
```

3. `syscall.c` - register new system calls (need to insert two lines for each system call)
```c
115:
extern int sys_sync(void);
148:
[SYS_sync]   sys_sync,
```

4. `sysfile.c` - implement new system calls
```c
int sys_sync(void) { (...) }
```

5. `user.h` - register functions
```c
int sync(void);
```

6. `usys.h` - register new system calls
```c
SYSCALL(sync)
```

<br>

### Core implementation: Milestone 2

#### struct log
```c
struct log {
  (...)
  int full;
  struct logheader lh;
};
```
- The integer variable `full` is added to notice the log region is full.

<br>

#### begin_op()

```c
void
begin_op(void)
{
(...)
    // ** do not care about multi threaded situation now
    else if(log.lh.n > (LOGSIZE-1)){
      // this op might exhaust log space; wait for commit.
      sleep(&log, &log.lock);
    }
  (...)
}
```
- Since we do not care about the multi threaded situation, I just changed a bit so it can sleep if the size it is commiting is too big to handle at once.

<br>

#### commit()

```c
static void
commit()
{
  if (log.lh.n > 0) {
    write_log();     // Write modified blocks from cache to log
    write_head();    // Write header to disk -- the real commit
    //install_trans(); // Now install writes to home locations
    //log.lh.n = 0;
    //write_head();    // Erase the transaction from the log
  }
}
```
- Three lines are commented out, and they will be called in `sync` system call.

<br>

#### log_write()

```c
void
log_write(struct buf *b)
{
  (...)
  if (log.lh.n >= LOGSIZE)
    panic("too big a transaction");
```
- If statement is changed to only consider one condition.

```c
  (...)
  if (i == log.lh.n) {
    log.lh.n++;
    // ** if it is full, set the flag
    if(log.lh.n == (LOGSIZE-1))
      log.full = 1;
  }
  b->flags |= B_DIRTY; // prevent eviction
  release(&log.lock);
}
```
- The variable `log.full` is set to notice that the log is now full, we need to `sync` it to the disk level.

<br>

#### end_op()

```c
  if(do_commit){
    // call commit w/o holding locks, since not allowed
    // to sleep with locks.
    commit();
    // ** if log region is full, then call sync()
    if(log.full)
     sync();
  }
```
- It can only commit to the log level with modified `commit()`, or to the disk level with `sync` system call.

<br>

#### sync()

```c
int
sync(void)
{
  if(log.lh.n < (LOGSIZE-1))
    return -1;
  if(log.lh.n > (LOGSIZE-1))
    return -1;
    
  install_trans(); // Now install writes to home locations
  log.lh.n = 0;
  write_head();    // Erase the transaction from the log
  return 0;
}
```
- It checks whether it is really full, then flush it to the disk level.

<br><br><br>

## *Conclusion :white_check_mark:*

### Milestone1
The integer variable `i` is changed a little bit from test to test not to print out too many comments.

![img2](https://user-images.githubusercontent.com/37931902/59430126-666a9400-8e1c-11e9-9724-63df5efbbf9d.png)

<br>

### Milestone2
Test is not done.

<br><br><br>

## *Reference :book:*
[1] Russ Cox, Frans Kaashoek and Robert Morris, "xv6 a simple, Unix-like teaching operating system", August 29, 2017, online access: https://pdos.csail.mit.edu/6.828/2018/xv6/book-rev10.pdf

<br><br><br>

## *Question :question:*

<br><br><br>

