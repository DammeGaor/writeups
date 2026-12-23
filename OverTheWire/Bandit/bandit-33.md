# Bandit: Level 33

In this document, we are going to be solving OverTheWire's Bandit Level 33. Being on this level assumes that you have completed Level 32.

## Level Goal

> After all this git stuff, it’s time for another escape. Good luck!

OverTheWire also tells us the commands that could be useful for this level:  
**sh, man**

## Walkthrough

To log in to the level, we will use the username **bandit22** and the password from the previous level.

![Alt text](images/bandit-33/1.png)

After logging in, we are greeted with a peculiar looking shell. It seems that none of our commands work, and everything is being capitalized.

![Alt text](images/bandit-33/2.png)

To break out of this, we will use ***$0*** which references a real working shell.

![Alt text](images/bandit-33/3.png)

Now we were able to access a real shell, even though it is still doesn't look the same, it works. To help make it more familiar, let us use the technique we learned before by using vim to use ***/bin/bash***.

![Alt text](images/bandit-33/4.png)
![Alt text](images/bandit-33/5.png)

Great, now we can use cat to display **bandit33**'s password.

![Alt text](images/bandit-33/6.png)

*Congratulations on completing Level 33!*  
***This is also currently the last level of the Bandit Wargame***.  

