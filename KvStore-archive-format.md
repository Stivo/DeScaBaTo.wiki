### Motivation for new format
DeScaBaTo was using zip files to store its data, for example blocks. A block is basically some bytes (1-100KB) and its hash value. To save this in zip was inconvenient:
* I needed to base64 encode the hash to use it as a filename
* The filename would be saved twice, once at the entry and once in an index in the back (high overhead)
* Good encryption, which also encrypts the filenames, was only available from TrueVFS, which had a lot of dependencies
* Ensuring data consistency with minimal losses after a crash was hard

Goals achieved with the KvStore archive format (*.kvs):
* The whole file is optionally encrypted, only the cryptographic parameters are left unencrypted
* Cryptography is up-to-date with todays recommendations ([AES](http://en.wikipedia.org/wiki/Advanced_Encryption_Standard) in [CTR](http://en.wikipedia.org/wiki/Block_cipher_mode_of_operation#Counter_.28CTR.29) mode, [SCrypt](http://en.wikipedia.org/wiki/Scrypt), HMAC)
* Allows random access to any part of the encrypted stream
* Overhead for each key value pair is very low: 3 bytes when not using CRC.
* The format is append only. In case of a crash, the last incomplete entry is simply deleted and the archive is valid
* Encryption can be parallelized

### Design of the KvStore format
To view the Pseudo EBNF for the file format, go to this [link](http://bottlecaps.de/rr/ui), enter the content of this [file](https://github.com/Stivo/DeScaBaTo/blob/master/core/doc/kvstore.txt) in the "Edit Grammar" Tab and click on "View Diagram".
This will show the Production rules for KvStore files, as implemented in DeScaBaTo.

The HmacOfFile at the end of an encrypted file is not implemented yet. 

### Cryptography used in the KvStore format
The algorithms used are:
* Encryption algorithm 0: AES/CTR/NoPadding
* Hmac Algorithm 0: HmacSHA256
* Key Derivation Algorithm 0:
  * SCrypt with parameters described in the file: iterations = 2^12, memoryFactor = 8, saltLength, keyLength 

These parameters are all saved unencrypted in the header of a KvStore. After the header, everything is encrypted. The HMAC is the first entry in the encrypted part, and verifies that the passphrase was correct. 

If several KvStore files are encrypted with the same passphrase, following applies:
* Each KvStore has different salts, ivs, and therefore a different key for the symmetric cypher
* Each KvStore can use different cryptographic parameters (key length, number of iterations for key derivation etc)
* An attacker can choose to brute-force the passphrase for the KvStore file with the cheapest cost

Further algorithms may be added later, as the format is highly extensible.