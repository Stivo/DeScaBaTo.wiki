To be able to recover from crashes, DeScaBaTo needs to know which files are completed and therefore contain no errors. If a file is deemed incomplete after a crash even though it is complete, there is no problem. Some effort may be lost, but the next backup that finishes will be correct.

Therefore the journal may mention only files that are complete. To achieve this, a line is added each time **after** the corresponding file has finished writing:
    Finished 39 temp.backup_2014-02-20.141729.315_1.zip
Each line has exactly two spaces before the filename. The first part is the name of the command, in this case that the file was finished. The number encodes the length of the filename. If the crash were to happen while the filename is written, the line would be invalid and easily recognizable as such.

All files, that look like they are part of the backup but are not mentioned in the journal, are deleted.

There is one extra case implemented, in case a file replaces several other files. In that case it's not possible to both update the journal with the deleted files and write the new files, an arbitrary crash could create an error state where both files are understood as part of the backup. 
If a file replaces other files, the journal contains a line like this:
    Finished_withUpdate 34 backup_2014-02-20.141729.315_2.zip
The name has changed to indicate that there is a journal update inside the newly created file. The new zip file contains then a small text file named journalUpdates.txt, which contains a list of filenames to be replaced with this file.

If a crash were to occur before all the replaced files were deleted, the journal handler knows which files to delete. If a crash were to occur before the new file is mentioned in the journal, the replacing file is deleted and that operation has to be repeated.

A file identifier, that was mentioned once in the journal, may never be used again.

These rules ensure the consistency of the backups even with arbitrary crashes, as long as we assume the file system is syncing correctly.