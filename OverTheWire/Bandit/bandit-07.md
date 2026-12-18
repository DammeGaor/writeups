# Bandit: Level 7

In this document, we are going to be solving OverTheWire's Bandit Level 7. Being on this level assumes that you have completed Level 6.

## Level Goal

> The password for the next level is stored somewhere on the server and has all of the following properties:  
- owned by user bandit7
- owned by group bandit6
- 33 bytes in size

OverTheWire also tells us the commands that could be useful for this level:  
**ls , cd , cat , file , du , find , grep**

## Walkthrough

We will start by connecting to the game server via SSH. Intuitively, the username for this machine is ***bandit6***. You should have the password by completing the previous level.

![Alt text](images/bandit-07/ssh.png)

We are now connected. Now, let us try and look for the password. The level tells us that the file is *somewhere* in the server. For starters. let us try to print our working directory by running ***pwd***.

![Alt text](images/bandit-07/pwd.png)

I see, we are in the home directory of user ***bandit6***. Now let us try finding the file by running the ***find*** command.

```bash
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

You can copy the code above to try it for yourself.

![Alt text](images/bandit-07/find.png)

As we can see, the command has successfully identified the file which falls upon the level's requirements.

Below is the breakdown:

| Flag  | Description|
|:-----:| :---------:|
|find /| Finds the file starting from the **root** directory |
| -user bandit7 | Filters for files owned by *bandit7*|
| -group bandit6 | Filters for files that belong to group *bandit6* |
|-size 33c | Shows only files that are 33 bytes in size |
| 2>/dev/null | Discards any errors for clean output |

Now, we have the file path of the password. Let us try running ***cat*** on it.

![Alt text](images/bandit-07/cat.png)

There's the password!

*Congratulations on completing Level 7!*  
[Proceed to Level 8](bandit-08.md) 