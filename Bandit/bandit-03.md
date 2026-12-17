# Bandit: Level 3

In this document, we are going to be solving OverTheWire's Bandit Level 3. Being on this level assumes that you have completed Level 2.

## Level Goal

> The password for the next level is stored in a file called --spaces in this filename-- located in the home directory.

OverTheWire also tells us the commands that could be useful for this level:  
**ls , cd , cat , file , du , find**

## Walkthrough

From the last level, we know that the username for this machine is ***bandit2***.  
We begin by connecting to the machine via SSH and entering the password from Level 2.

```bash
ssh bandit2@bandit.labs.overthewire.org -p 2220
```

![Alt text](images/bandit-03/ssh.png)

Similar to the previous level, the password is also in a file within the home directory.  
We use ***ls*** to list the files.

![Alt text](images/bandit-03/ls.png)

This time, the file name is **--spaces in this filename--**. To read this, we use ***cat*** again and apply the same technique we used previously.
> [!NOTE]
> We will wrap the filename in quotations to account for the spaces.
```bash
cat ./"--spaces in this filename--"
```

![Alt text](images/bandit-03/cat.png)

It worked! Let us now save the password and proceed.
 
*Congratulations on completing Level 3!*  
[Proceed to Level 4](bandit-04.md) 