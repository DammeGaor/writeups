# Bandit: Level 17

In this document, we are going to be solving OverTheWire's Bandit Level 17. Being on this level assumes that you have completed Level 16.

## Level Goal

> The credentials for the next level can be retrieved by submitting the password of the current level to a port on localhost in the range 31000 to 32000. First find out which of these ports have a server listening on them. Then find out which of those speak SSL/TLS and which don’t. There is only 1 server that will give the next credentials, the others will simply send back to you whatever you send to it.  
Helpful note: Getting “DONE”, “RENEGOTIATING” or “KEYUPDATE”? Read the “CONNECTED COMMANDS” section in the manpage.

OverTheWire also tells us the commands that could be useful for this level:  
**ssh, telnet, nc, ncat, socat, openssl, s_client, nmap, netstat, ss**

## Walkthrough

Let us first SSH into the game server using the username ***bandit16*** and password from the previous level.

![Alt text](images/bandit-17/ssh.png)

To solve the level, the instructions tell us to **submit the current password on a specific port** on *localhost*. To do this, let us use ***nmap*** to scan the host for active ports and their services.

```bash
nmap -T4 -sV -Pn -n -p 31000-32000 localhost
```

Below is the breakdown for each ***nmap*** flag used.

| flag   | description |
| :----: | :---------: |
|-T4|agressive scan timing (faster)|
|-sV|show services|
|-Pn|skip host pinging|
|-n|skip DNS resolution|
|-p 31000-32000|scans only the range|


![Alt text](images/bandit-17/nmap.png)

As we can see, a total of **5 ports** came back as result. Four of which echoes, and two of which "speaks" *SSL*. Since we are looking for a port that doesn't just echo what we send, it must be port ***31790***.

First let's try to see what the SSL/echo port does.

![Alt text](images/bandit-17/wrong_ncat.png)

As expected, it simply bounces our input back to us. Now, let's try the correct port.

![Alt text](images/bandit-17/ncat.png)

Here, we see a private key. This must be the login credentials we are going to use for the next level. Don't forget to copy and paste it to a file!

*Congratulations on completing Level 17!*  
[Proceed to Level 18](bandit-18.md) 

