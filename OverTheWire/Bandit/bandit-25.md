# Bandit: Level 25

In this document, we are going to be solving OverTheWire's Bandit Level 25. Being on this level assumes that you have completed Level 24.

## Level Goal

> A daemon is listening on port 30002 and will give you the password for bandit25 if given the password for bandit24 and a secret numeric 4-digit pincode. There is no way to retrieve the pincode except by going through all of the 10000 combinations, called brute-forcing. You do not need to create new connections each time.

## Walkthrough

In this level, we will connect via SSH using the username **bandit24** and the password from the previous level.

![Alt text](images/bandit-25/ssh.png)

To test the connection, let us first try connecting to the daemon on **port 30002**.

![Alt text](images/bandit-25/nc.png)

Let's try submitting the password and a random 4-digit pincode.

![Alt text](images/bandit-25/pass.png)

As expected, it was wrong. However, given that the code is only 4-digits, this makes it much easier to brute-force given that there are only 10000 possible combinations from 0000 to 9999.

Stemming from what we learned from the previous levels, we can write a script to essentially automate this. But first, let us make a temporary directory to act as our sandbox.

![Alt text](images/bandit-25/mktemp.png)

Great, now let us write the script to brute force the code with the password.

![Alt text](images/bandit-25/script.png)

Before running the script, make sure to add the permissions to be executed.

![Alt text](images/bandit-25/run.png)

We can now check the contents of **results.txt**.

![Alt text](images/bandit-25/head.png)

It seems that the script worked. Now let's find the answer by filtering the contents of **results.txt** to only show results **NOT** containing the word "Wrong".

 ![Alt text](images/bandit-25/final_cat.png)

*Congratulations on completing Level 25!*  
[Proceed to Level 26](bandit-26.md) 

