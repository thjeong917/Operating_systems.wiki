*This markdown is for ELE3021 Hanyang University Operating Systems class.  
Our goal is to expand the maximum size a file can have by implementing double indirect block to increase the capacity of the file.<br>*

## **<br>Idea**
-------------------------------------------------------------------
### Expand the maximum size of a file

* A file system relies on data structures about the files, beside the file content. The former are called metadata(data that describe data). Each file is associated with an inode, which is identified by an integer number, often referred to as an i-number or inode number. Each inode stores the attributes and disk block location(s) of the file’s data. The inode number indexes a table of inodes in a known location on the device. From the inode number, the kernel’s file system driver can access the inode contents, including the location of the file - thus allowing access to the file.

* In xv6, there are 12 direct blocks and 1 indirect block which points 128 blocks originally. To implement double indirect, I removed a single indirect block, and made double indirect block which points 128*128 blocks total at the end of 'addrs', keeping total block number 13 as same as original.

* In conclusion, addrs[0] ~ addrs[10] point direct blocks, addrs[11] is single indirect block, and addrs[12] is double indirect block.


## **Structure**
---------------------------------------------------------------------

### *File : file.h*

```cpp
struct inode {
  uint dev;           // Device number
  uint inum;          // Inode number
  int ref;            // Reference count
  struct sleeplock lock;
  int flags;          // I_VALID
  short type;         // copy of disk inode
  short major;
  short minor;
  short nlink;
  uint size;
  uint addrs[NDIRECT+2];
};
```
* changed `addrs` from `NDIRECT + 1` to `NDIRECT + 2`. It is same as both 13, but means different because number of `NDIRECT` is now 11, and there is also double indirect.


### *File : param.h*

```cpp
#define FSSIZE       2000  // size of file system in blocks
```
* It is specified in Project 4 specification to define `FSSIZE` as 2000.


### *File : fs.h*

```cpp
#define NDIRECT 11
#define NINDIRECT (BSIZE / sizeof(uint)) // 128
#define NDINDIRECT (NINDIRECT * NINDIRECT) // 128*128
#define MAXFILE (NDIRECT + NINDIRECT + NDINDIRECT)

// On-disk inode structure
struct dinode {
  short type;           // File type
  short major;          // Major device number (T_DEV only)
  short minor;          // Minor device number (T_DEV only)
  short nlink;          // Number of links to inode in file system
  uint size;            // Size of file (bytes)
  uint addrs[NDIRECT+2];   // Data block addresses
};
```

* changed `NDIRECT` to 11
* defined `NDINDIRECT` which means total blocks of double indirect as 128 * 128
* By implementing double indirect, `MAXFILE` should increase by `NDINDIRECT`, which is 128 * 128.


### *FILE : fs.c*
#### static uint bmap(struct inode *ip, uint bn);

```cpp
static uint
bmap(struct inode *ip, uint bn)
{
    uint addr, *a;
    struct buf *bp;
    if(bn < NDIRECT){
        if((addr = ip->addrs[bn]) == 0)
            ip->addrs[bn] = addr = balloc(ip->dev);
        return addr;
    }
    bn -= NDIRECT;
    if(bn < NINDIRECT){
        // Load indirect block, allocating if necessary.
        if((addr = ip->addrs[NDIRECT]) == 0)
            ip->addrs[NDIRECT] = addr = balloc(ip->dev);
        bp = bread(ip->dev, addr);
        a = (uint*)bp->data;
        if((addr = a[bn]) == 0){
            a[bn] = addr = balloc(ip->dev);
            log_write(bp);
        }
        brelse(bp);
        return addr;
    }
    bn -= NINDIRECT;
    
    // Load double indirect block, allocating if necessary.
    if(bn < NINDIRECT * NINDIRECT){
        if((addr = ip->addrs[NDIRECT+1]) == 0)
            ip->addrs[NDIRECT+1] = addr = balloc(ip->dev);
        bp = bread(ip->dev, addr);
        a = (uint*)bp->data;
        //use quotient as index
        if((addr = a[bn / NINDIRECT]) == 0){
            a[bn / NINDIRECT] = addr = balloc(ip->dev);
            log_write(bp);
            //bwrite(bp);
        }
        brelse(bp);
        bp = bread(ip->dev, addr);
        a = (uint*)bp->data;
        
        //use remainder as offset
        if((addr = a[bn % NINDIRECT]) == 0){
            a[bn % NINDIRECT] = addr = balloc(ip->dev);
            log_write(bp);
            //bwrite(bp);
        }
        brelse(bp);
        return addr;
    }
    panic("bmap: out of range");
}
```
* The content (data) associated with each inode is stored in blocks on the disk. 
* The first `NDIRECT` block numbers are listed in `ip->addrs[]`.  The next `NINDIRECT` blocks are listed in block `ip->addrs[NDIRECT]`.
* Finally, double indirect blocks are listed in block `ip->addrs[NDIRECT+1]`.
* Implementing double indirect, at first I was thinking of 2 dimensional array, but it was not available. So I divided `bn` with `NINDIRECT` so that I can use quotient and remainder as index.


#### static void itrunc(struct inode *ip);

```cpp
static void
itrunc(struct inode *ip)
{
  int i, j, k, l;
  struct buf *bp, *bp2;
  uint *a, *b;
  for(i = 0; i < NDIRECT; i++){
    if(ip->addrs[i]){
      bfree(ip->dev, ip->addrs[i]);
      ip->addrs[i] = 0;
    }
  }
  if(ip->addrs[NDIRECT]){
    bp = bread(ip->dev, ip->addrs[NDIRECT]);
    a = (uint*)bp->data;
    for(j = 0; j < NINDIRECT; j++){
      if(a[j])
        bfree(ip->dev, a[j]);
    }
    brelse(bp);
    bfree(ip->dev, ip->addrs[NDIRECT]);
    ip->addrs[NDIRECT] = 0;
  }
  
  // change addrs[12] as double indirect
  if(ip->addrs[NDIRECT+1]){
    bp = bread(ip->dev, ip->addrs[NDIRECT+1]);
    a = (uint*)bp->data;
    for(k = 0; k < NINDIRECT; k++){
       if(a[k]){
           //cprintf("DOUBLE ENTERED\n");
           bp2 = bread(ip->dev, a[k]);
           b = (uint*)bp2->data;
           for(l = 0; l < NINDIRECT; l++){
              if(b[l])
                  bfree(ip->dev, b[l]);
           }
           brelse(bp2);
           bfree(ip->dev, a[k]);
           a[k]=0;
       }   
    }
    brelse(bp);
    bfree(ip->dev, ip->addrs[NDIRECT+1]);
    ip->addrs[NDIRECT+1] = 0;
  }
  ip->size = 0;
  iupdate(ip);
}
```

* Truncate inode (discard contents).
* Only called when the inode has no links to it (no directory entries referring to it) and has no in-memory reference to it (not an open file or current directory).
* In double indirect block, it needs to go through 2 for loops for using `bfree()` to free a disk block.


## **Result**
-----------------------------------------------------------------------
![os_3_1](https://user-images.githubusercontent.com/33930852/64948973-23084180-d8b3-11e9-9e10-00dbc0ef4bcc.png)
![os_3_2](https://user-images.githubusercontent.com/33930852/64948975-23084180-d8b3-11e9-99e2-fcb432a682d5.png)
