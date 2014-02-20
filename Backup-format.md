The backup file format is derived from Duplicatis upcoming block storage engine, as described [here](https://code.google.com/p/duplicati/downloads/detail?name=Block-basedstorageformat.pdf&can=2&q=).

The goals of the storage format are:
* Minimize storage needed for an incremental backup
* Never change existing files, always create new ones
* Evolvability: All data is encoded either directly binary or in json formats. The version used to create the file is always referenced in a file, so future program versions can read an old format correctly.
* Standards: Zip archives & json encodings can be read in any language. Unfortunately the zip.raes archive type for encrypted archives is not standard and may only have an implementation in java. It depends on the zip file format and AES encryption and is open source, so its not locked-in.
* Allow arbitrary compression algorithms to be used for blocks
* Volumes can be removed if volume indexes are created

A backup consists of these files:
* backup.json: A json files that contains the configurated settings for this backup.
* files-journal.txt: A text file containing the names of all finished files.
* backup_2014-02-20.141729.315_2.zip: This contains the description of the files, folders and symlinks contained in this backup. The contents of the file are referenced by a hash pointing to a block or a hashlist. This file is needed for each incremental backup.
* hashlists_2.zip: This file contains hashlists, in json encoded. Hashlists define for each file hash the hashes for each block that describes its content. These are not directly linked to a backup, the same file can be linked to many backups. For all files longer than the block size an entry is created herein, describing the list of hashes for the given hash.
* volume_0.zip: The volume with the stored blocks. The blocks are in a folder named blocks/, their filenames are base64 url encoded hashes of their content.
* volume_0.index.zip: A zip file containing a file named index. Its content is the list of hashes of blocks that are saved in volume_0.zip. This file is optional, and its creation can be enabled by adding --create-indexes to the command line.

The blocks in the volume all start with a single byte which indicates the compression algorithm used to compress it. See the full list in the corresponding [java source file](https://github.com/Stivo/DeScaBaTo/blob/master/core/src/main/java/ch/descabato/CompressionMode.java). The rest of the block has to be decompressed using the correct algorithm and its hash should be the one encoded  in the filename.

All the zip files contain a file named manifest.txt, which encodes the version used to create this file and the date when it was created with json. The backup and hashlist files contain also a file named files.txt, which is a json encoded list of all contained serialized objects, including the serializer used (json, bson or smile).

The hash lists are encoded in json format (may be binary encoded with bson or smile). 