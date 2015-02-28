DeScaBaTo is highly tuned for local backups. It backs up 50 GiB in a matter of minutes with gzip compression.

### Threading
While backing up DeScaBaTo always uses exactly one thread for reading inputs and one thread for writing to the volumes. Each block is read once into memory and written once to disk. In between it is hashed, compared to a list of stored blocks, compressed and encrypted. The threads that do IO do no computations, so that they are IO bound. The other threads do the CPU bound tasks. Most calls are asynchronous, so threads don't have to wait on other threads.

### Data locality
When backing up for the first time, the data locality will be good. The files are read in order and the blocks will, more or less, be saved in order. However as the number of backups increases, the volumes may become more fragmented. 

First backup | 1  | 2 | 3  | 4  | 5 | 6  | 7 |
---|:----:|:----:|:----:|:----:|:----:|:----:|:----:|
Second backup | 1  | 2 | 8  | 4  | 5 | 9 | 10 |
Third backup | 11 | 2 | 8  | 12 | 5 | 9 | 13 |

As fragmentation increases, backup speed will stay high, since the reads and writes there are still sequential. For restoring however, speed will drop due to non-sequential reads.
Currently no defragmentation or even compaction strategy is implemented. 