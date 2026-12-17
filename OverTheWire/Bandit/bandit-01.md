# Bandit: Level 1

In this document, we are going to be solving OverTheWire's Bandit Level 1. Being on this level assumes that you have completed Level 0.

## Level Goal

> The password for the next level is stored in a file called readme located in the home directory. Use this password to log into bandit1 using SSH. Whenever you find a password for a level, use SSH (on port 2220) to log into that level and continue the game.

OverTheWire also tells us the commands that could be useful for this level:  
**ls , cd , cat , file , du , find**

## Walkthrough

 As the level mentions, we are looking for a file named *readme* in the home directory. To do this, we use the ***ls*** command to enumerate the files in the current directory.

 ![Alt text](images/bandit-01/ls.png)

 We can now see the *readme*. To read its contents, we use the ***cat*** command.

![Alt text](images/bandit-01/cat.png)

Above, we see the contents of the *readme* file including the password for the [next level](bandit-02.md).

**The password you are looking for is: *[redacted]***

It is also worth mentioning that this now is a great time to make a note for all the passwords and findings that we will be having.

*Congratulations on completing Level 1!*  
[Proceed to Level 2](bandit-02.md) 


![Alt text](images/bandit-00/machine_ready.png) 

*-- end of level ---*

Proceed to [Level 1](bandit-01.md)
