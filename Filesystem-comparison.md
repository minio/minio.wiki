## Ext4
### Pros
* Consistent performance
### Cons
* Maximum number of files fixed to inodes available on **filesystem creation**

## BTRFS
### Pros
* Compression saves a lot of space for text files
### Cons
* Very slow delete performance, bad for expiring/deleting old files, see https://unix.stackexchange.com/questions/28756/what-is-the-most-high-performance-linux-filesystem-for-storing-a-lot-of-small-fi

### AWS EFS
### Pros
* Pay only for storage used, grows and shrinks automatically
* Uses NFSv4, can be used for multiple instance simultaneosly

### Cons
* Performance only grows if storage size increases
* Can't handle too much concurrency from a single instance, see https://docs.aws.amazon.com/efs/latest/ug/troubleshooting.html#troubleshooting-efs-fileop-errors

