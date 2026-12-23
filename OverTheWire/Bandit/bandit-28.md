# Bandit: Level 28

In this document, we are going to be solving OverTheWire's Bandit Level 28. Being on this level assumes that you have completed Level 27.

## Level Goal

> There is a git repository at ssh://bandit27-git@bandit.labs.overthewire.org/home/bandit27-git/repo via the port 2220. The password for the user bandit27-git is the same as for the user bandit27.  
From your local machine (not the OverTheWire machine!), clone the repository and find the password for the next level. This needs git installed locally on your machine.

OverTheWire also tells us the commands that could be useful for this level:  
**git**

## Walkthrough

For this level, we are simply tasked to clone a repository via SSH into our local machine and find the password.

```bash
git clone ssh://bandit27-git@bandit.labs.overthewire.org:2220/home/bandit27-git/repo
```

![Alt text](images/bandit-28/git.png)

The password is just the password that we got from the previous level.

![Alt text](images/bandit-28/ls.png)

Looks like the clone was a success. Let us now try to navigate the directory and look for the password.

![Alt text](images/bandit-28/cat.png)

The password was inside the README file!

*Congratulations on completing Level 28!*  
[Proceed to Level 29](bandit-29.md) 

