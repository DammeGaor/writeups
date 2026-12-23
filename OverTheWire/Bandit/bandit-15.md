# Bandit: Level 15

In this document, we are going to be solving OverTheWire's Bandit Level 15. Being on this level assumes that you have completed Level 14.

## Level Goal

> The password for the next level can be retrieved by submitting the password of the current level to port 30000 on localhost.

OverTheWire also tells us the commands that could be useful for this level:  
**ssh, telnet, nc, openssl, s_client, nmap**

## Walkthrough

Let us first SSH into the game server using the username ***bandit14*** and password from the previous level.

![Alt text](images/bandit-15/ssh.png)

According to the level, we just have to connect to **localhost**'s port **30000**. Let us use ***netcat*** for this and submit the password.

![Alt text](images/bandit-15/netcat.png)

There we go! There's the password!

*Congratulations on completing Level 15!*  
[Proceed to Level 16](bandit-16.md) 

