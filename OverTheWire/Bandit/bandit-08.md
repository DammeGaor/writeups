# Bandit: Level 8

In this document, we are going to be solving OverTheWire's Bandit Level 8. Being on this level assumes that you have completed Level 7.

## Level Goal

> The password for the next level is stored in the file data.txt next to the word **millionth**.

OverTheWire also tells us the commands that could be useful for this level:  
**man, grep, sort, uniq, strings, base64, tr, tar, gzip, bzip2, xxd**

## Walkthrough

Again let's connect via SSH using the username ***bandit7*** and password from the previous level.

![Alt text](images/bandit-08/ssh.png)

Let's analyze the level description. It says that we are looking for a certain **data.txt**. Let's begin by checking for files in our current directory.

![Alt text](images/bandit-08/ls.png)

There's the file! Let's try using cat on it to read its contents.

![Alt text](images/bandit-08/cat.png)

It seems that the file is relatively large. It would be a hassle to manually search the file for the word **millionth**. Let us try using ***grep***.

```bash
grep "millionth" data.txt
```

![Alt text](images/bandit-08/grep.png)

There's the password! If the ***find*** command was particularly useful for finding files with specific attributes and properties, ***grep*** is useful for searching inside of actual files.

In our command, we simply used grep to locate the word **millionth** within **data.txt**, which in turn has the password right beside it.

*Congratulations on completing Level 8!*  
[Proceed to Level 9](bandit-09.md) 