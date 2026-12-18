# Bandit: Level 10

In this document, we are going to be solving OverTheWire's Bandit Level 10. Being on this level assumes that you have completed Level 9.

## Level Goal

> The password for the next level is stored in the file data.txt in one of the few human-readable strings, preceded by several ‘=’ characters.

OverTheWire also tells us the commands that could be useful for this level:  
**man, grep, sort, uniq, strings, base64, tr, tar, gzip, bzip2, xxd**

## Walkthrough

Let us first SSH into the game server using the username ***bandit9*** and password from the previous level.

![Alt text](images/bandit-10/ssh.png)

Again, the level tells us that the password is in **data.txt**. Let us try and preview the contents of the file with ***head*** and ***tail***.

![Alt text](images/bandit-10/head.png)
![Alt text](images/bandit-10/tail.png)

The contents seem to be a mix of both human-readable and unreadable characters. Let us try processing the data to only show readable characters.

![Alt text](images/bandit-10/strings.png)

Great, now let's filter the output to only show those that are preceded with "="s.

```bash
strings data.txt | grep "==="
```
![Alt text](images/bandit-10/grep.png)

That should be the password! Don't forget to save it.

*Congratulations on completing Level 10!*  
[Proceed to Level 11](bandit-11.md) 