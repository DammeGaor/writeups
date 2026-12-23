# Bandit: Level 30

In this document, we are going to be solving OverTheWire's Bandit Level 30. Being on this level assumes that you have completed Level 29.

## Level Goal

> There is a git repository at ssh://bandit29-git@bandit.labs.overthewire.org/home/bandit29-git/repo via the port 2220. The password for the user bandit29-git is the same as for the user bandit29.  
From your local machine (not the OverTheWire machine!), clone the repository and find the password for the next level. This needs git installed locally on your machine.

OverTheWire also tells us the commands that could be useful for this level:  
**git**

## Walkthrough

Again, we are going to clone a repository, this time, to get the password for **bandit30**. We will start by cloning.

![Alt text](images/bandit-30/1.png)

After cloning, let us check the files inside the repository again and see what we have.

![Alt text](images/bandit-30/2.png)

Upon checking, it would seem that we may not have much since the **README.md** doesn't tell us much. We can also check the logs again but there's nothing too.

But what we can check also are the existing branches of this git repository. We will use the ***branch*** command.

![Alt text](images/bandit-30/3.png)

As we can see, there are multiple other branches other than the **master** branch. According to the **README.md** earlier, there are no passwords in production. So the most sensible place to check would be the development branch.

Let us run ***git switch dev***.

![Alt text](images/bandit-30/pass.png)

Here, we can see that the password for **bandit30** is very well exposed. Nice!

*Congratulations on completing Level 30!*  
[Proceed to Level 31](bandit-31.md) 

