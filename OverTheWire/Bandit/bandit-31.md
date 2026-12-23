# Bandit: Level 31

In this document, we are going to be solving OverTheWire's Bandit Level 31. Being on this level assumes that you have completed Level 30.

## Level Goal

> There is a git repository at ssh://bandit30-git@bandit.labs.overthewire.org/home/bandit30-git/repo via the port 2220. The password for the user bandit30-git is the same as for the user bandit30.  
From your local machine (not the OverTheWire machine!), clone the repository and find the password for the next level. This needs git installed locally on your machine.

OverTheWire also tells us the commands that could be useful for this level:  
**git**

## Walkthrough

In this level, we are going to clone a repository again. Let us use the password from the last level to authenticate ourselves.

![Alt text](images/bandit-31/1.png)

Starting the level, as usual, we will try to get more information to what we have. Using ***ls***, it seems that we have a **README.md** file in our home directory.

![Alt text](images/bandit-31/2.png)

Upon checking the logs, the branches, the stats, it points us to nothing but the basic **README.md**. But we still have another git command to explore, ***tag***.

Tag is basically like a branch, except it names one specific commit.

![Alt text](images/bandit-31/3.png)

As you can see, there is a tag named secret. We can then use git show like usual but replace the commit id with the tag.

![Alt text](images/bandit-31/4.png)

There we go! There's the password for the next level.

*Congratulations on completing Level 31!*  
[Proceed to Level 32](bandit-32.md) 

