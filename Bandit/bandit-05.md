# Bandit: Level 5

In this document, we are going to be solving OverTheWire's Bandit Level 5. Being on this level assumes that you have completed Level 4.

## Level Goal

> The password for the next level is stored in the only human-readable file in the inhere directory. Tip: if your terminal is messed up, try the “reset” command.

OverTheWire also tells us the commands that could be useful for this level:  
**ls , cd , cat , file , du , find**

## Walkthrough

As you probably have guessed, the username for this machine is going to be ***bandit4***. 
We begin by connecting to the machine via SSH and entering the password from Level 4.

```bash
ssh bandit4@bandit.labs.overthewire.org -p 2220
```

![Alt text](images/bandit-05/ssh.png)

For this level, we are looking for a "human-readable" file containing the password. Let us start by running ***ls*** to see what we're working with.

![Alt text](images/bandit-05/ls.png)

As we can see, we're working with another ***inhere*** folder again. Let's ***cd*** into this to see the files within.

![Alt text](images/bandit-05/cd_inhere.png)

Next, let's look for the file containing the password. Let's do another ***ls*** command but this time add the ***-a*** flag.

![Alt text](images/bandit-05/ls_la.png)

We can see multiple documents, seemingly identical, but the level tells us that only one is going to be human-readable. To do this, we'll use the ***file*** command.

```bash
file ./*
```

> This scans the directory and outputs its best guess on the filetype.

![Alt text](images/bandit-05/file.png)

From this result, we see one file tagged with *"ASCII text"*. This must be the file we are looking for. Let's read its contents using ***cat***.

![Alt text](images/bandit-05/cat.png)

We found it. Let us now save the password and proceed.
 
*Congratulations on completing Level 5!*  
[Proceed to Level 6](bandit-06.md) 