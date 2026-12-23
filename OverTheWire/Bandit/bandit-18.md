# Bandit: Level 18

In this document, we are going to be solving OverTheWire's Bandit Level 18. Being on this level assumes that you have completed Level 17.

## Level Goal

> There are 2 files in the homedirectory: passwords.old and passwords.new. The password for the next level is in passwords.new and is the only line that has been changed between passwords.old and passwords.new

> Note: If you have solved this level and see ‘Byebye!’ when trying to log into bandit18, this is related to the next level, bandit19

OverTheWire also tells us the commands that could be useful for this level:  
**cat, grep, ls, diff**

## Walkthrough

Let us first SSH into the game server using the private key that we got from the previous level. Remember to modify the permissions on the file before running ***SSH***.

![Alt text](images/bandit-18/ssh.png)

To solve the level, let us simply use the ***diff*** command to compare the two files in our home directory for any changes.

![Alt text](images/bandit-18/diff.png)

There, we see the changes from **password.old** to **password.new**. It would appear that the change occured on line 42 on both files.

Let's now save the password for the next level.

*Congratulations on completing Level 18!*  
[Proceed to Level 19](bandit-19.md) 

