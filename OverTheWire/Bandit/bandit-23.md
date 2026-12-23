# Bandit: Level 23

In this document, we are going to be solving OverTheWire's Bandit Level 23. Being on this level assumes that you have completed Level 22.

## Level Goal

> A program is running automatically at regular intervals from cron, the time-based job scheduler. Look in /etc/cron.d/ for the configuration and see what command is being executed.

NOTE: Looking at shell scripts written by other people is a very useful skill. The script for this level is intentionally made easy to read. If you are having problems understanding what it does, try executing it to see the debug information it prints.

OverTheWire also tells us the commands that could be useful for this level:  
**cron, crontab, crontab(5) (use “man 5 crontab” to access this)**

## Walkthrough

In this level, we will connect via SSH using the username **bandit22** and the password from the previous level.

![Alt text](images/bandit-23/ssh.png)

Similar to the previous level, let us enumerate the files in  **/etc/cron.d/** using ***ls***.

![Alt text](images/bandit-23/ls.png)

Again, we see a couple of cron jobs from the results. Let us check the contents of **cronjob_bandit23**.

![Alt text](images/bandit-23/observe.png)

After checking the files, we were able to get a hold of a shell script from **bandit23**. Observing the logic, it seems that the script outputs a hash of a string and uses it as name of a file which contains the user's password.

To get the hash, we will simply replicate the process and pass **bandit23**'s name.

![Alt text](images/bandit-23/cat.png)

After getting the hash, we simply access the contents of the file. There's the password! Don't forget to save it.

*Congratulations on completing Level 23!*  
[Proceed to Level 24](bandit-24.md) 

