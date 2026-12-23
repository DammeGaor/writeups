# Bandit: Level 26

In this document, we are going to be solving OverTheWire's Bandit Level 26. Being on this level assumes that you have completed Level 25.

## Level Goal

> Logging in to bandit26 from bandit25 should be fairly easy… The shell for user bandit26 is not /bin/bash, but something else. Find out what it is, how it works and how to break out of it. 
NOTE: if you’re a Windows user and typically use Powershell to ssh into bandit: Powershell is known to cause issues with the intended solution to this level. You should use command prompt instead.

OverTheWire also tells us the commands that could be useful for this level:  
**ssh, cat, more, vi, ls, id, pwd**

## Walkthrough

In this level, we will connect via SSH using the username **bandit25** and the password from the previous level.

![Alt text](images/bandit-26/ssh.png)

To begin this level, let us use ***ls*** in our home directory to see if we have anything to work with.

![Alt text](images/bandit-26/ls.png)

Cool, it seems that we have **bandit26**'s private key. In a terminal on our own machine, we can use ***scp*** to copy the file and make our own copy of it.

![Alt text](images/bandit-26/scp.png)

To use the file, we should first modify its permissions and SSH into **bandit26** after.

![Alt text](images/bandit-26/sshkey_1.png)
![Alt text](images/bandit-26/sshkey_2.png)

It seems that we were in fact able to login as **bandit26**, however, the connection abrupty ends shortly after. This must be in-connection to the level description that bandit26 is not using ***/bin/bash***. We can investigate it further by checking what they are using.

Let us use ***cat*** and ***grep*** to search for bandit26 in the **/etc/passwd** file of the bandit server.

![Alt text](images/bandit-26/grep.png)

Here, we can see that instead of **/bin/bash**, **bandit26** is using a file called *showtext* in **/usr/bin/**. Let us investigate this even further by reading the contents of the file.

![Alt text](images/bandit-26/more.png)

It seems that everytime we login as **bandit26**, it invokes the showtext file which in turn shows a **text.txt** file using the ***more*** command. The reason why our connection abrupty ends is because the **exit 0** is executed right after the file.

To break out of this, we can use a special interaction with ***more*** that will allow us to run **vim** and commands while inside. For this, our terminal has to be small enough so that more will not be able to fully execute in one go.

![Alt text](images/bandit-26/small.png)

As seen above, I resized the terminal to be small enough so that hardly enough text will be shown.

![Alt text](images/bandit-26/move_invoked.png)

Great, we successfully simulated it. While in this view, we can press "v" to launch vim and execute commands.

```bash
:e /etc/bandit_pass/bandit26
```

After clicking enter, we are displayed **bandit26**'s password.

![Alt text](images/bandit-26/password.png)


*Congratulations on completing Level 26!*  
[Proceed to Level 27](bandit-27.md) 

