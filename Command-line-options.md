## Command line options
This might get bigger later
### encrypt
```shell script
xorenc encrypt <in-file>
```
Encrypts in-file using the random number generator and the file structure above. (create: archive.aiz)  
Example:
```shell script
xorenc encrypt liams-secrets-no-touchy.txt
```
### decrypt
```shell script
xorenc decrypt <in-file>
```
Decrypts in-file using itself. (create: archive.bin)  
Example:
```shell script
xorenc decrypt liams-secrets-no-touchy.aiz
```
### keys-extract
```shell script
xorenc keys-extract <in-file>
```
Takes all 32 keys out of in-file, and puts them in keys.bin.  
_It also replaces the keys header after the change was made, so be careful not to lose your keys.bin file or else your encrypted file is lost forever._  
Example:  
```shell script
xorenc keys-extract liams-secrets-no-touchy.aiz
# Now 'xorenc decrypt liams-secrets-no-touchy.aiz' errors with:
#
# This archive's keys have been seperated/extracted.
# To decrypt this file, obtain keys.bin and put it in this directory.
# Then run 'xorenc keys-insert liams-secrets-no-touchy.aiz'
# Now you can decrypt the file.
#
# This is why i'm telling you to be careful with this command.
```
### keys-insert
```shell script
xorenc keys-insert <in-file>
```
Puts all 32 keys back into in-file after they were taken out by **keys-extract**  
```shell script
xorenc keys-insert liams-secrets-no-touchy.aiz
```