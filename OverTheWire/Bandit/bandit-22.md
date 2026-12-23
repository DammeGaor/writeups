# Bandit: Level 22

In this document, we are going to be solving OverTheWire's Bandit Level 22. Being on this level assumes that you have completed Level 21.

## Level Goal

> A program is running automatically at regular intervals from cron, the time-based job scheduler. Look in /etc/cron.d/ for the configuration and see what command is being executed.

OverTheWire also tells us the commands that could be useful for this level:  
**cron, crontab, crontab(5) (use “man 5 crontab” to access this)**

## Walkthrough

In this level, we will connect via SSH using the username **bandit21** and the password from the previous level.

![Alt text](images/bandit-22/ssh.png)

To begin the level, let us enumerate the files in  **/etc/cron.d/** using ***ls***.

![Alt text](images/bandit-22/ls.png)

From the results, the most interesting one would be the **cronjob_bandit22**. Since we have read permissions for this file, let us check its contents using **cat**.

![Alt text](images/bandit-22/cat_1.png)

From the results, we can imply that the cron job is running a certain **cronjob_bandit22.sh** from the **/usr/bin** directory. Let us check and see if we can check its contents.

![Alt text](images/bandit-22/cat_2.png)

I see. It seems that the cron job is creating a temporary file in **/tmp** which contains the password of **bandit22**. It also seems that it gives read permissions to everyone.

Let us try reading the file.

![Alt text](images/bandit-22/cat_3.png)

There's the password! Don't forget to save it.

*Congratulations on completing Level 22!*  
[Proceed to Level 23](bandit-23.md) 

