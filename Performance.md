DeScaBaTo is highly tuned for local backups. It backs up 50 GiB in a matter of minutes with gzip compression.

### Compression
DeScaBaTo chooses between multiple different compression algorithms. By trading off compression speed vs size of backup for each file individually it can select the optimal algorithm in most cases. This turns out to be [zstd](https://facebook.github.io/zstd/) mostly.

### Read once, write once
1. DeScaBaTo checks whether the file last modified timestamp has changed since the last backup, if it has not, it can skip reading a file immediately.
1. If a file has to be backed up (it's name is not known with that last modified timestamp), it will be read exactly once. The content may be written if it is new, so every byte will be at most written once as well.
1. Everything is running in one thread for simplicity.

### Data locality
When backing up for the first time, the data locality will be good. The files are read in order and the blocks will, more or less, be saved in order. However as the number of backups increases, the volumes may become more fragmented. 

First backup | 1  | 2 | 3  | 4  | 5 | 6  | 7 |
---|:----:|:----:|:----:|:----:|:----:|:----:|:----:|
Second backup | 1  | 2 | 8  | 4  | 5 | 9 | 10 |
Third backup | 11 | 2 | 8  | 12 | 5 | 9 | 13 |

As fragmentation increases, backup speed will stay high, since the reads and writes there are still sequential. For restoring however, speed will drop due to non-sequential reads.
Currently no defragmentation or even compaction strategy is implemented. 