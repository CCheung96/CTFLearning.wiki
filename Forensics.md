## GREP 

* grep (General Regular Expression Parser) 
* egrep (Extended GREP), equivalent to grep –E 
* fgrep (Fixed GREP), equivalent to grep –F 
* rgrep (Recursive GREP), equivalent to grep –r 

Note: egrep and fgrep are considered deprecated in many systems—it's better to use grep -E and grep -F instead for modern scripts. 

Using Grep: [https://ryanstutorials.net/linuxtutorial/grep.php](https://ryanstutorials.net/linuxtutorial/grep.php)  

Using Find: [https://www.plesk.com/blog/various/find-files-in-linux-via-command-line/](https://www.plesk.com/blog/various/find-files-in-linux-via-command-line/) 

## Sleuthkit 

Decompressing a .gz file: gzip –d [file_name] or gunzip [file_name] 

Netcat: nc saturn.picoctf.net 52279: accesses a checker program on the saturn.picoctf.net server 

### Layers:  

* Media (prepend ‘mm’): lowest level, providing key information to access the deeper layers, but not the data itself 
    * Mmls, ie. ‘media list’ - Display the partition layout of a volume system  (partition tables) 

* Block (prepend ‘blk’): second-lowest level. The block layer is the numbers of the disk image broken into equal-sized chunks called ‘blocks’. 
    * Blkcat, ie. ‘block concatenate’ -  Outputs the contents of a single block 

* Inode (prepend ‘i’): the bookkeeping layer of a disk image. It’s like the table of contents, with the chapter numbers being like the inodes, and the pages like the blocks of a file.   
    * icat, ie. ‘Inode concatenate’ - Outputs a single file based on its inode number. 

* Filename (prepend ‘f’): the outermost layer that people interact with the most 
    * Fls, ie. ‘filename list’ - Lists the files on an image starting at the root 

        ![image](https://github.com/user-attachments/assets/de6f4a32-c73e-46f1-874f-f3133c79334b)

## Decryption 

* strings: used to see the text or binary data inside a file  
    * -t [option]: Print the offset within the file before each string. Specify ‘o’ to display the result in octal, ‘x’ for hexadecimal, or ‘d’ for decimal 
* openssl aes256 –salt –in [file_name] -out [filename] -k [key] 
    * -d: decode
    * apparently this is deprecated. The better way would be to use -iter or -pbkdf2
    * However, it does need to be decoded with the same specifications that were used to encode it
