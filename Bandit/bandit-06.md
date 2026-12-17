# Bandit: Level 6

In this document, we are going to be solving OverTheWire's Bandit Level 6. Being on this level assumes that you have completed Level 5.

## Level Goal

> The password for the next level is stored in a file somewhere under the *inhere* directory and has all of the following properties:
- human-readable
- 1033 bytes in size
- not executable

OverTheWire also tells us the commands that could be useful for this level:  
**ls , cd , cat , file , du , find**

## Walkthrough

You probably know it by know, the username for this machine is going to be ***bandit5***. 
We begin by connecting to the machine via SSH and entering the password from Level 5.

```bash
ssh bandit5@bandit.labs.overthewire.org -p 2220
```

![Alt text](images/bandit-06/ssh.png)

For this level, it says that we are looking for a file under the ***inhere*** directory. Before anything, let's ***cd*** into the directory and move from there.

![Alt text](images/bandit-06/cd.png)

According to the level description, the file containing the password has to have these properties: **1) human-readable 2) 1033 bytes in size and 3) not executable**.

Let us first check the contents of the ***inhere*** directory with ***ls -a***.

![Alt text](images/bandit-06/ls_la.png)

It appears that the ***inhere*** directory contains quite a lot of subfolders. When we try to check each folder, we can see a lot more files. It will be tiresome to manually check each one.

Thankfully, the ***find*** command lets us filter through all three properties at once.

```bash
find . -type f -size 1033c ! -executable -exec ls -h {} +
```

![Alt text](images/bandit-06/find.png)

To help us better understand the command, here is the description for each flag.

| Flag | Description|
|:-----:| |
|find .| Find the file in this directory |
| -type f | Ensures that it outputs regular files only|
| -size 1033c | Chooses only files that are 1033 bytes (c) |
|! -executable | Only non-executables
| -exec | Executes the commands after it |
| ls -h {} | Shows the result in the terminal |
| + | Terminates the -exec command |

The command shows exactly one file falling into the set filters. The path is ***./maybehere07/.file2***. Let us read the file's content using ***cat***.

![Alt text](images/bandit-06/cat.png)
 
There's the password! Don't forget to save it.

*Congratulations on completing Level 6!*  
[Proceed to Level 7](bandit-07.md) 