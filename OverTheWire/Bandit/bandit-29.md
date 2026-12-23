# Bandit: Level 29

In this document, we are going to be solving OverTheWire's Bandit Level 29. Being on this level assumes that you have completed Level 28.

## Level Goal

> There is a git repository at ssh://bandit28-git@bandit.labs.overthewire.org/home/bandit28-git/repo via the port 2220. The password for the user bandit28-git is the same as for the user bandit28.  
From your local machine (not the OverTheWire machine!), clone the repository and find the password for the next level. This needs git installed locally on your machine.

OverTheWire also tells us the commands that could be useful for this level:  
**git**

## Walkthrough

Similarly to the last level, we are going to clone a repository, this time, to get the password for **bandit29**. We will start by cloning.

![Alt text](images/bandit-29/git.png)
![Alt text](images/bandit-29/ls.png)

Let us first check what the repository contains.

![Alt text](images/bandit-29/readme.png)

It contains a readme, which has a username and password. However, the password is censored.

Let us check the logs if the repository if we can retrieve valuable information.

![Alt text](images/bandit-29/log.png)

After running ***git log***, we can see that there is a "fix info leak" commit message. This might be worth it to investigate. Let us check further using  ***git show < commit_id >***

![Alt text](images/bandit-29/pass.png)

Great! We were able to see the previous version of the **README.md** file. This looks to be the password of user **bandit29**.

*Congratulations on completing Level 29!*  
[Proceed to Level 30](bandit-30.md) 

