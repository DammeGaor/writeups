# Bandit: Level 12

In this document, we are going to be solving OverTheWire's Bandit Level 12. Being on this level assumes that you have completed Level 11.

## Level Goal

> The password for the next level is stored in the file data.txt, where all lowercase (a-z) and uppercase (A-Z) letters have been rotated by 13 positions.

OverTheWire also tells us the commands that could be useful for this level:  
**man, grep, sort, uniq, strings, base64, tr, tar, gzip, bzip2, xxd**

## Walkthrough

Let us first SSH into the game server using the username ***bandit11*** and password from the previous level.

![Alt text](images/bandit-12/ssh.png)

The level tells us that the password we are looking for is in **data.txt**. Let us check if the file is in our current directory.

![Alt text](images/bandit-12/ls.png)

Next, let us try reading into the file to see how it looks.

![Alt text](images/bandit-12/cat.png)

It looks like gibberish. This must be the encoding the level was talking about.

Since the letters are said to be rotated 13 letters for both uppercase and lowercase, we can simply start our alphabet at the 13th letter.

```bash
cat data.txt | tr "A-Za-z" "N-ZA-Mn-za-m"
```

As seen above, we used the translate (**tr**) command. On the first argument, we simply defined our alphabet, both uppercase and lowercase.

On the second argument, we shifted both (uppercase/lowercase) alphabet by 13 letters.

This tells the command that we are going to replace the letters from the first argument to their corresponding letter in the second argument.

![Alt text](images/bandit-12/tr.png)

As you can see, we successfully decoded the password. 

> This is also known as ROT13 ciphering.

*Congratulations on completing Level 12!*  
[Proceed to Level 13](bandit-13.md) 