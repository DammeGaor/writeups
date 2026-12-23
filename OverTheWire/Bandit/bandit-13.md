# Bandit: Level 13

In this document, we are going to be solving OverTheWire's Bandit Level 13. Being on this level assumes that you have completed Level 12.

## Level Goal

> The password for the next level is stored in the file data.txt, which is a hexdump of a file that has been repeatedly compressed. For this level it may be useful to create a directory under /tmp in which you can work. Use mkdir with a hard to guess directory name. Or better, use the command “mktemp -d”. Then copy the datafile using cp, and rename it using mv (read the manpages!)

OverTheWire also tells us the commands that could be useful for this level:  
**grep, sort, uniq, strings, base64, tr, tar, gzip, bzip2, xxd, mkdir, cp, mv, file**

## Walkthrough

Let us first SSH into the game server using the username ***bandit12*** and password from the previous level.

![Alt text](images/bandit-13/ssh.png)

According to the level, the password is inside **data.txt**. However, upon opening the file, we are greeted with a bunch of numbers. This must be the hexdump of the file that the level is talking about.

![Alt text](images/bandit-13/head.png)

Before anything, the level suggests that we make our own directory under **/tmp** so we can have our own folder to work on. We will navigate to **/tmp** first and run **mktemp -d**.

```bash
bandit12@bandit:~$ cd /tmp
bandit12@bandit:/tmp$ mktemp -d
/tmp/tmp.YwzZVCDoDr
bandit12@bandit:/tmp$ cd /tmp/tmp.YwzZVCDoDr
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ 
```

Great! Now we have a sandbox to play with. Right now, it is empty, so let's copy the **data.txt** in the user's home directory here to ours.

```bash
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ cp /home/bandit12/data.txt .
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ ls
data.txt
```

We know that **data.txt** doesn't tell us much, so let us remove the **.txt** extension by using ***mv***. We are essentially moving the file into the same directory, but without the extension.

```bash
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ mv data.txt data
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ ls
data
```

Also, we know that the information within the file is a hexdump of a repeatedly compressed file. Let us use ***xxd*** to reverse this and transform the file into it's binary form so we can work with it better.

```bash
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ xxd -r data > binary
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ ls
binary  data

```

Now, we can use the file command to check the file format of **binary**.

```bash
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ file binary
binary: gzip compressed data, was "data2.bin", last modified: Sun Oct 25 13:37:05 2026, max compression, from Unix, original size modulo 2^32 580
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ mv binary binary.gz
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ ls
binary.gz  data
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ gzip -d binary.gz
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ ls
binary  data

```

According to the results, the file format was **gzip**. We can extract this to get further information, however, when it comes to **gzip**, it is essential that the file has the correct extension. For this, we simply use ***mv*** again to rename the file to have the **.gz** extension. Now, we can finally extract it.

Let us run the file again through the ***file*** command to get more information.

```bash
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ file binary
binary: bzip2 compressed data, block size = 900k
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ mv binary binary.bz2
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ bzip2 -d binary.bz2
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ ls
binary  data
```

Now, the file became a **bzip2** compressed file. Similar to **gzip**, we renamed the file to have a **.bz2** extension for the sake of extraction. The command for exctracting **bzip2** files is ***bzip2 -d***.

Again let's run the ***file*** command again to get more information.

```bash
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ file binary
binary: gzip compressed data, was "data4.bin", last modified: Sun Oct 25 13:37:05 2026, max compression, from Unix, original size modulo 2^32 20480
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ mv binary binary.gz
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ gzip -d binary.gz
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ ls
binary  data
```

It appears that the file extracted was a gzip again. Let us do the same process and extract it.

Then, let us use ***file*** again.

```bash
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ file binary
binary: POSIX tar archive (GNU)
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ tar -x -f binary
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ ls
binary  data  data5.bin
```

This time, the file extracted was a **tar** file. To extract this, we use the flags:  
** -x (to extract)  
 -f (for filename)**  
We see that the extracted file came out to be a **data5.bin**.

Let us get more information about it again and continue the pattern.

```bash
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ file data5.bin
data5.bin: POSIX tar archive (GNU)
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ tar -x -f data5.bin
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ ls
binary  data  data5.bin  data6.bin
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ file data6.bin
data6.bin: bzip2 compressed data, block size = 900k
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ mv data6.bin data6.bz2
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ bzip2 -d data6.bz2
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ ls
binary  data  data5.bin  data6
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ file data6
data6: POSIX tar archive (GNU)
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ tar -x -f data6
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ ls
binary  data  data5.bin  data6  data8.bin
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ file data8.bin
data8.bin: gzip compressed data, was "data9.bin", last modified: Sun Oct 25 13:37:05 2026, max compression, from Unix, original size modulo 2^32 49
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ mv data8.bin data8.gz
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ gzip -d data8.gz
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ ls
binary  data  data5.bin  data6  data8
bandit12@bandit:/tmp/tmp.YwzZVCDoDr$ file data8
data8: ASCII text
```

Finally, the resulting file came out to be an **ASCII file**. Let us read and see what it contains.

![Alt text](images/bandit-13/cat.png)

There's the password! Don't forget to save it.

*Congratulations on completing Level 13!*  
[Proceed to Level 14](bandit-14.md) 

