# Bandit: Level 4

In this document, we are going to be solving OverTheWire's Bandit Level 4. Being on this level assumes that you have completed Level 3.

## Level Goal

> The password for the next level is stored in a hidden file in the *inhere* directory.

OverTheWire also tells us the commands that could be useful for this level:  
**ls , cd , cat , file , du , find**

## Walkthrough

As you probably have guessed, the username for this machine is going to be ***bandit3***. 
We begin by connecting to the machine via SSH and entering the password from Level 3.

```bash
ssh bandit3@bandit.labs.overthewire.org -p 2220
```

![Alt text](images/bandit-04/ssh.png)

In this level, the file containing the password is not in the home directory. Instead, we will look for a directory called ***inhere***. We will use ***ls*** to check what we have in our current directory.

![Alt text](images/bandit-04/ls.png)

As we can see, an ***inhere*** is here. We can ***cd*** into this to see the files within.

![Alt text](images/bandit-04/cd.png)

Next, let's look for the file containing the password. Let's do another ***ls*** command.

![Alt text](images/bandit-04/ls_fail.png)

Nothing appears. If you would remember, the file containing the password is said to be *hidden*. Let's try this:

```bash
ls -a
```

> Passing -a to ls reveals hidden files and directories

![Alt text](images/bandit-04/ls_a.png)

Now we see the hidden file. It's name is: ***...Hiding-From-You***  
Let's try reading the contents of the file.

```bash
cat ./"...Hiding-From-You"
```

![Alt text](images/bandit-04/cat.png)

It worked! Let us now save the password and proceed.
 
*Congratulations on completing Level 4!*  
[Proceed to Level 5](bandit-05.md) 