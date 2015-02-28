The backup file format is derived from Duplicatis upcoming block storage engine, as described [here](https://code.google.com/p/duplicati/downloads/detail?name=Block-basedstorageformat.pdf&can=2&q=).

The goals of the storage format are:
* Minimize storage needed for an incremental backup
* Never change existing files, always create new ones
* Evolvability: All data is encoded either directly binary or in json formats. The version used to create the file is always referenced in a file, so future program versions can read an old format correctly.
* Low overhead with [kvstore format](https://github.com/Stivo/DeScaBaTo/wiki/KvStore-archive-format)
* Allow arbitrary compression algorithms to be used for blocks
* Volumes can be removed if volume indexes are created

### Storage Format: Backup folder metadata

There are two files with information about this backup location:

* backup.json: A json files that contains the configurated settings for this backup.
* files-journal.txt: A text file containing the names of all finished files and whether the last backup completed successfully.

### Storage Format: Backup data

![Storage Format](https://raw.githubusercontent.com/Stivo/DeScaBaTo/master/doc/internals/storage-format.png)

Then there are 4 types of files to contain the actual backups:

* Volumes contain the actual data. They always contain a hash (16 bytes for MD5) and the corresponding block (1-100Kb), which is compressed with one of the compression algorithms. The first byte of the value determines which one. See the full list in the corresponding [java source file](https://github.com/Stivo/DeScaBaTo/blob/master/core/src/main/java/ch/descabato/CompressionMode.java).
* The hashlists store the hashes for the blocks of large files. The file hash is used as a key here.
* The backup_*.kvs file contains all the metadata of the files in the backup. This includes posix attributes, last modified dates and more.
* The indexes are optional. By storing the index while backing up the volume does not have to be searched for all entries, which basically is a linked list. This improves performance when reading a backup.

All the kvs files contain a key named manifest, which encodes the version used to create this file and the date when it was created with json. 
