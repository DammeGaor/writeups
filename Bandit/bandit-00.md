# Bandit: Level 0

In this document, we are going to be solving OverTheWire's Bandit Level 0.

## Level Goal

> The goal of this level is for you to log into the game using SSH. The host to which you need to connect is bandit.labs.overthewire.org, on port 2220. The username is bandit0 and the password is bandit0. Once logged in, go to the Level 1 page to find out how to beat Level 1.

OverTheWire tells us the command that will be useful for this level: **ssh**

## Walkthrough

In our machine, we follow basic SSH syntax to connect to level 0.  
This is currently what we know:

username: **bandit0**  
password: **bandit0**

Using these credentials, we **SSH** into the system using the command:

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

![Alt text](images/bandit-00/ssh_into.png)

After typing in the password, we are successfully connected.

![Alt text](images/bandit-00/machine_ready.png)

*Congratulations on completing Level 0!*  
[Proceed to Level 1](bandit-01.md)

