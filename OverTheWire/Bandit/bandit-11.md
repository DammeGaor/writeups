# Bandit: Level 11

In this document, we are going to be solving OverTheWire's Bandit Level 11. Being on this level assumes that you have completed Level 10.

## Level Goal

> The password for the next level is stored in the file data.txt, which contains base64 encoded data.

OverTheWire also tells us the commands that could be useful for this level:  
**man, grep, sort, uniq, strings, base64, tr, tar, gzip, bzip2, xxd**

## Walkthrough

Let us first SSH into the game server using the username ***bandit10*** and password from the previous level.

![Alt text](images/bandit-11/ssh.png)

We are looking for a file named **data.txt**. Let us check our current directory by using ***ls***.

![Alt text](images/bandit-11/ls.png)

Let us try reading the contents of the file.

![Alt text](images/bandit-11/cat.png)

It seems that this is the **base64-encoded** data the level is referring to.

Let us use the ***base64 -d*** command to decode this.

![Alt text](images/bandit-11/base64.png)

> We passed the output of cat to decode (**-d**) it using **base64**.

Now we have the password!

*Congratulations on completing Level 11!*  
[Proceed to Level 12](bandit-12.md) 
