# Bandit: Level 2

In this document, we are going to be solving OverTheWire's Bandit Level 2. Being on this level assumes that you have completed Level 1.

## Level Goal

> The password for the next level is stored in a file called - located in the home directory.

OverTheWire also tells us the commands that could be useful for this level:  
**ls , cd , cat , file , du , find**

## Walkthrough

From the last level, we know that the username for this machine is ***bandit1***.  
We begin by connecting to the machine via SSH and entering the password from Level 1.

```bash
ssh bandit1@bandit.labs.overthewire.org -p 2220
```

![Alt text](images/bandit-02/ssh.png)

Similar to the previous level, the password to the next is in a file **"-"** in the home directory. Intuitively, we try the command ***cat -*** to read the contents of the file.

![Alt text](images/bandit-02/wrong_cat.png)

But doing so, the command doesn't seem to work. We will terminate the command with ***Ctrl + C*** (^C). This time let's try with ***cat ./-***.

![Alt text](images/bandit-02/cat.png)

It worked! This is because passing **"./-"** to cat tells the command to look for a certain file named **"-"** in the current directory, rather than passing just **"-"** which ***cat*** doesn't recognize as a file.

Let us now save the password and proceed.
 

*Congratulations on completing Level 2!*  
[Proceed to Level 3](bandit-03.md) 


