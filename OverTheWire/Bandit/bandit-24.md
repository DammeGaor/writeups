# Bandit: Level 24

In this document, we are going to be solving OverTheWire's Bandit Level 24. Being on this level assumes that you have completed Level 23.

## Level Goal

> A program is running automatically at regular intervals from cron, the time-based job scheduler. Look in /etc/cron.d/ for the configuration and see what command is being executed.  
NOTE: This level requires you to create your own first shell-script. This is a very big step and you should be proud of yourself when you beat this level!  
NOTE 2: Keep in mind that your shell script is removed once executed, so you may want to keep a copy around…

OverTheWire also tells us the commands that could be useful for this level:  
**chmod, cron, crontab, crontab(5) (use “man 5 crontab” to access this)**

## Walkthrough

In this level, we will connect via SSH using the username **bandit23** and the password from the previous level.

![Alt text](images/bandit-24/ssh.png)

To start the level, let us first check the file on **/etc/cron.d/** for the configuration.

![Alt text](images/bandit-24/ls.png)

This time let us check **cronjob_bandit24** to see what it's running.

![Alt text](images/bandit-24/cat_1.png)

We can now see what it's running. Let's investigate further using ***cat***.

![Alt text](images/bandit-24/cat_2.png)

Here, we can see that exact script that the cronjob is running. It would seem that it runs everything in this folder as long as it belongs to **bandit23** and then immediately deletes it.

In this level, we are expected to write our own script to retrieve bandit24's password. It is important to remember that the cronjob has bandit24's permissions.

First, let us make our own temporary directory and set its permissions so we have our own sandbox to play around with.

![Alt text](images/bandit-24/mktemp.png)

Now inside our sandbox, let us create a script using ***nano***.

![Alt text](images/bandit-24/nano.png)

Inside nano, let us write the script that we want the cronjob to do.

```bash
#!/bin/bash

cat /etc/bandit_pass/bandit24 > /tmp/tmp.7wZafP3O6z/password
```

Let us check the contents of the script using ***cat***.

![Alt text](images/bandit-24/cat_3.png)

In the script, since we have **bandit24**'s permissions, we are simple copying the contents of their password file to our own copy (*password*).

Let us not forget to open permissions for the script, and also create the expected password file where the copied password will be stored (also with permissions).

![Alt text](images/bandit-24/chmod.png)

Now let us copy the script to the directory included in the cron job.

![Alt text](images/bandit-24/cp.png)

After 1 minute, we can now check the contents of password to see if the script worked.

![Alt text](images/bandit-24/cat_4.png)

And it worked! There's **bandit24**'s password, ready to be used for the next level.

*Congratulations on completing Level 24!*  
[Proceed to Level 25](bandit-25.md) 

