# Bandit: Level 19

In this document, we are going to be solving OverTheWire's Bandit Level 19. Being on this level assumes that you have completed Level 18.

## Level Goal

> The password for the next level is stored in a file readme in the homedirectory. Unfortunately, someone has modified .bashrc to log you out when you log in with SSH.

OverTheWire also tells us the commands that could be useful for this level:  
**ssh, ls, cat**

## Walkthrough

In this level, we initially to try to connect to **bandit18** via ***SSH***.

![Alt text](images/bandit-19/ssh_fail.png)

Unfortunately, as the level mentions, after putting our login credentials, the SSH connection instantly fails.

Upon further research, we found out that we can query commands at the end of the SSH command to interact with the user's bash. Let's try with ***ls***.

> [!NOTE]
**.bashrc** is the bash that we get everytime we log in. This is where we type commands and instructions. Using the method below essentially spawns a non-interactive bash; which doesn't need **.bashrc**.

![Alt text](images/bandit-19/ls.png)

As we can see, after putting our credentials, the bash enumerated the contents of the home directory which shows a **readme** as the level mentions.

Now, let's use cat to read the contents and reveal the password.

![Alt text](images/bandit-19/cat.png)

There's the password. Let's now save the password for the next level.

*Congratulations on completing Level 19!*  
[Proceed to Level 20](bandit-20.md) 

