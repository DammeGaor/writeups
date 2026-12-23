# Bandit: Level 16

In this document, we are going to be solving OverTheWire's Bandit Level 16. Being on this level assumes that you have completed Level 15.

## Level Goal

> The password for the next level can be retrieved by submitting the password of the current level to port 30001 on localhost using SSL/TLS encryption.  
**Helpful Note**: Getting “DONE”, “RENEGOTIATING” or “KEYUPDATE”? Read the “CONNECTED COMMANDS” section in the manpage.

OverTheWire also tells us the commands that could be useful for this level:  
**ssh, telnet, nc, ncat, socat, openssl, s_client, nmap, netstat, ss**

## Walkthrough

Let us first SSH into the game server using the username ***bandit15*** and password from the previous level.

![Alt text](images/bandit-16/ssh.png)

To get the password for this level, we simply have to connect to ***localhost* on port 30001** via **SSL**.

### Method 1: via raw openSSL

```bash
openssl s_client -connect localhost:30001 -quiet
```
![Alt text](images/bandit-16/openssl.png)

### Method 2: via ncat

```bash
ncat --ssl localhost 30001
```
![Alt text](images/bandit-16/ncat.png)

Both methods return the same result which should be the password. Don't forget to save it!

*Congratulations on completing Level 16!*  
[Proceed to Level 17](bandit-17.md) 

