# Bandit: Level 14

In this document, we are going to be solving OverTheWire's Bandit Level 14. Being on this level assumes that you have completed Level 13.

## Level Goal

> The password for the next level is stored in /etc/bandit_pass/bandit14 and can only be read by user bandit14. For this level, you don’t get the next password, but you get a private SSH key that can be used to log into the next level. Look at the commands that logged you into previous bandit levels, and find out how to use the key for this level.  
If you need help with this level: a hint file can be found in the home directory.
Make sure to read the error messages as they are informative.

OverTheWire also tells us the commands that could be useful for this level:  
**ssh, scp, umask, chmod, cat, nc, install**

## Walkthrough

Let us first SSH into the game server using the username ***bandit13*** and password from the previous level.

![Alt text](images/bandit-14/ssh.png)

According to the level, we are looking for a file that only a certain **bandit14** can read. Let us use ***ls*** to see what we have.

![Alt text](images/bandit-14/ls.png)

As we can see, there is a **sshkey.private** file. Let us check the head to see its contents.

![Alt text](images/bandit-14/head.png)

This seems to be the private key for the user **bandit14**. Let us copy this to our local machine using ***scp*** so we can use it.

![Alt text](images/bandit-14/scp.png)

Done! Now that we "own" the file, let us modify its permissions so we can use it to SSH into **bandit14**.

![Alt text](images/bandit-14/chmod.png)

Let's SSH into **bandit14** using this command:

```bash
ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220
``` 
![Alt text](images/bandit-14/we_are_in.png)

And we are in! Now that we are **bandit14**, let us access the file in **/etc/bandit_pass/bandit14**.

![Alt text](images/bandit-14/cat.png)

There we go! There's the password!

*Congratulations on completing Level 14!*  
[Proceed to Level 15](bandit-15.md) 

