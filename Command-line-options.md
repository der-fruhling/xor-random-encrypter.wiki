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