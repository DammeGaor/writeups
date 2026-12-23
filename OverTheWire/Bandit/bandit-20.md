# Bandit: Level 20

In this document, we are going to be solving OverTheWire's Bandit Level 20. Being on this level assumes that you have completed Level 19.

## Level Goal

> To gain access to the next level, you should use the setuid binary in the homedirectory. Execute it without arguments to find out how to use it. The password for this level can be found in the usual place (/etc/bandit_pass), after you have used the setuid binary.

## Walkthrough

In this level, we will connect via SSH using the username **bandit19** and the password from the previous level.

![Alt text](images/bandit-20/ssh.png)

The level says that a setuid binary is in the home directory. Let us use ***ls*** with ***-la*** flag to see all files including hidden ones with their permissions.

![Alt text](images/bandit-20/ls.png)

Here, the permissions show that the setuid bit (**s**) is set on the *bandit20-do* file that is owned by **bandit20**. Additionally, it shows that we belong to the group that can execute the file. Let us try running it.

![Alt text](images/bandit-20/run.png)

Great, all we need to do is to append the command after running the file. The level says the password is in /etc/bandit_pass/user.

![Alt text](images/bandit-20/cat.png)

There's the password!

*Congratulations on completing Level 20!*  
[Proceed to Level 21](bandit-21.md) 

