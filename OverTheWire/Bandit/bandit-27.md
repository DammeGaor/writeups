# Bandit: Level 27

In this document, we are going to be solving OverTheWire's Bandit Level 27. Being on this level assumes that you have completed Level 26.

## Level Goal

> Good job getting a shell! Now hurry and grab the password for bandit27!

OverTheWire also tells us the commands that could be useful for this level:  
**ls**

## Walkthrough

In this level, we are still going to be using the vim we created back in **Level 26**.

To begin, let us use the ***:shell*** feature of vim. But before this, let us set **/bin/bash** as the shell to be used.

![Alt text](images/bandit-27/set.png)

Let us now use the shell by running **:shell**.

![Alt text](images/bandit-27/shell.png)

Success! Now we are able to use a proper shell as **bandit26**. Let us try checking our home directory to see what we have.

![Alt text](images/bandit-27/ls.png)

It seems that we can run this **bandit27-do** file. Let us run it and pass a command right after to hopefully extract **bandit27**'s password.

![Alt text](images/bandit-27/cat.png)

Great! Now we have the password.

*Congratulations on completing Level 27!*  
[Proceed to Level 28](bandit-28.md) 

