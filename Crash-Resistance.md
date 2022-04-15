To be able to recover from crashes, DeScaBaTo needs to know which files are completed and therefore contain no errors. 
DeScaBaTo only uses two types of files:
- DBexports: During writing, a temp prefix is added. Once writing finished, the file is renamed to it's final name. 
- Volumes: Volumes are only kept if they are referenced from a finished dbexport.

The assumption is that the underlying file system guarantees that writes to the volumes finish properly when the file handle is closed, and therefore the rename of the dbexport will be happening later.

In any case, the verify command allows checking the backup for consistency.