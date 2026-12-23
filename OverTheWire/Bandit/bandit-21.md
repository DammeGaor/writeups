# Bandit: Level 21

In this document, we are going to be solving OverTheWire's Bandit Level 21. Being on this level assumes that you have completed Level 20.

## Level Goal

> There is a setuid binary in the homedirectory that does the following: it makes a connection to localhost on the port you specify as a commandline argument. It then reads a line of text from the connection and compares it to the password in the previous level (bandit20). If the password is correct, it will transmit the password for the next level (bandit21).  
NOTE: Try connecting to your own network daemon to see if it works as you think

OverTheWire also tells us the commands that could be useful for this level:  
**ssh, nc, cat, bash, screen, tmux, Unix ‘job control’ (bg, fg, jobs, &, CTRL-Z, …)**

## Walkthrough

In this level, we will connect via SSH using the username **bandit20** and the password from the previous level.

![Alt text](images/bandit-21/ssh.png)

Similar to the previous level, we have another setuid binary in the home directory. Let's check it again using ***ls -la***.

![Alt text](images/bandit-21/ls.png)

This time, the level tells us that running **./suconnect** expects that we are going to be connected to a certain port on localhost.

It also expects that the connection has a line of text waiting to be read by **./suconnect**. For this, let us open a connection using netcat (**nc**) at port 9876 and pass the previous level's password using echo.

![Alt text](images/bandit-21/echo.png)

Great, we now established a listener on port 9876. Now let's run **./suconnect**.

![Alt text](images/bandit-21/run.png)

There's the password, don't forget to save it!

*Congratulations on completing Level 21!*  
[Proceed to Level 22](bandit-22.md) 

