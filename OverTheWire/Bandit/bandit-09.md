# Bandit: Level 9

In this document, we are going to be solving OverTheWire's Bandit Level 9. Being on this level assumes that you have completed Level 8.

## Level Goal

> The password for the next level is stored in the file data.txt and is the only line of text that occurs only once.

OverTheWire also tells us the commands that could be useful for this level:  
**man, grep, sort, uniq, strings, base64, tr, tar, gzip, bzip2, xxd**

## Walkthrough

Again let's connect via SSH using the username ***bandit8*** and password from the previous level.

![Alt text](images/bandit-09/ssh.png)

Let us first check our current directory using ***ls***.

![Alt text](images/bandit-09/ls.png)

Let us try printing the contents of **data.txt** and find the password.

![Alt text](images/bandit-09/cat.png)

It seems that the file contains a lot of lines containing random characters. We cannot possibly find the password manually. Let us try using some tools.

The level gives us the first clue. Let us properly order the lines using ***sort*** so it's easier to see.

![Alt text](images/bandit-09/sort.png)

We can also notice that many of the lines are duplicates. Since we are looking for a line that occurs only once, let's use a pipe ( **|** ) to feed the output to ***uniq***.

![Alt text](images/bandit-09/uniq.png)

> [!NOTE]
> It is essential to first sort the data because **uniq** only checks adjacent fields.
  Bonus: ***-u*** is the flag for selecting an entry that appears only once.

That should be the password!

*Congratulations on completing Level 9!*  
[Proceed to Level 10](bandit-10.md) 