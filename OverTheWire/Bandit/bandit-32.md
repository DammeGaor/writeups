# Bandit: Level 32

In this document, we are going to be solving OverTheWire's Bandit Level 32. Being on this level assumes that you have completed Level 31.

## Level Goal

> There is a git repository at ssh://bandit31-git@bandit.labs.overthewire.org/home/bandit31-git/repo via the port 2220. The password for the user bandit31-git is the same as for the user bandit31.  
From your local machine (not the OverTheWire machine!), clone the repository and find the password for the next level. This needs git installed locally on your machine.

OverTheWire also tells us the commands that could be useful for this level:  
**git**

## Walkthrough

In this level, we are going to clone a repository again. Let us use the password from the last level to authenticate ourselves.

![Alt text](images/bandit-32/1.png)

Reading the **README.md** inside the repository, it seems that it want us to create a file called **key.txt** containing a message and push it to the master branch.

![Alt text](images/bandit-32/2.png)

To do this, we will use a couple of commands:
```bash
echo 'May I come in?' > key.txt  # This stores the message to key.txt
```
```bash
git add -f key.txt # This adds the file to the list of files to be committed. -f also forces the file, bypassing the .gitignore.
```

```bash
git commit -m "pushing key.txt" # finalizes the commit
```

![Alt text](images/bandit-32/3.png)

Finally, we can push our own version to the ***master*** branch, this time having the **key.txt**.

![Alt text](images/bandit-32/4.png)

This also gives us the password for the next level.

*Congratulations on completing Level 32!*  
[Proceed to Level 33](bandit-33.md) 

