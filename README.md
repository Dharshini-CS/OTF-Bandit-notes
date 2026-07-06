## Bandit0 
- The goal of this level is for you to log into the game using SSH.
- The host to which you need to connect is bandit.labs.overthewire.org, on port 2220. The username is bandit0 and the password is bandit0.
- Syntax : ``` ssh username@hostname -p portnumber ```
- For example: ```ssh bandit0@bandit.labs.overthewire.org -p 2220```
- password : bandit0

## Bandit0 -> Bandit1 
- The password for the next level is stored in a file called readme located in the home directory.
- command : ``` ls ```
    - list directory contents.
- command : ``` cat ```
    - syntax : ```cat filename.txt```
    - print on the standard output.

## Bandit1 -> Bandit2
- The password for the next level is stored in a file called - located in the home directory.

**NOTE : When a file name starts with "-", it is important to prefix it with "./".**

For example: ```cat ./-data.txt```
- Command used :
    - ls
    - cat

## Bandit2 -> Bandit3
- The password for the next level is stored in a file called --spaces in this filename-- located in the home directory.

**NOTE : When a file name contains spaces, it should be enclosed in quotation marks ("").**

For example : ``` cat "Hello All.txt"
- However this file has both spaces and "-" so its impotant to enclosed within quotations and prefixed with "./"
- for example: ``` cat ./"--spaces in this filename--" ```
- Command used:
    - ls
    - cat

## Bandit3 -> Bandit4
- The password for the next level is stored in a hidden file in the inhere directory.
- Command : ``` ls -a ```
    - "-a"  is an option used to expose the hidden files
- Commands used:
    - ls 
    - cat
    - ls -a

## Bandit4 -> Bandit5
- The password for the next level is stored in the only human-readable file in the inhere directory. 

**NOTE : Using file command, if the output shows “ASCII text” or “UTF-8 Unicode text,” the file is human-readable. Binary files will instead show formats like “ELF executable” or “data.**

- Syntax : ```file filename.txt```
- Example: ``` file ./-file07.txt ``` 
- Commands used:
    - ls
    - cd
    - file
    - cat ( ``` cat ./-file07 ```)

## Bandit5 -> Bandit6
- The password for the next level is stored in a file somewhere under the inhere directory and has all of the following properties:
    human-readable
    1033 bytes in size
    not executable
- Command : find 
    - search for files in a directory hierarchy.
    - Syntax : find [path] [options] [expression]
    - Example : ``` find -type f -size 1033c ``` (for Bandit5)

**NOTE : To know more about find command use ```man find ```.**

- Command used:
    - ls
    - cd
    - find 
    - cat

## Bandit6 -> Bandit7
- The password for the next level is stored somewhere on the server and has all of the following properties:
    owned by user bandit7
    owned by group bandit6
    33 bytes in size
- Command : pwd 
    - To print the current working directory.
- Command used:
    - ls
    - pwd 
    - cd /
    - find 
    - cat
- Example : ``` find -type f -user bandit7 -group bandit6 -size 33c``` (for bandit6 and then find the file without denied permission)
or 
- Example : ``` find -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null/ ```
- 2> means “redirect stderr (errors)”.
- /dev/null is a special “black hole” file — anything written there is discarded.
- NOTE : 0< file → redirect stdin (read input from a file instead of keyboard).
        1> file → redirect stdout (write normal output to a file).
        2> file → redirect stderr (write error messages to a file).

## Bandit7 -> Bandit8
- The password for the next level is stored in the file data.txt next to the word millionth
- Command : grep 
    - print lines that match patterns
    - Syntax : grep "string/word_to_match"
- Piping and redirection is the means by which we may connect these streams between programs and     files to direct data in interesting and useful ways.
- Example : ``` cat data.txt | grep millionth ``` (for Bandit7)
- Command used:
    - ls
    - cat 

## Bandit8 -> Bandit9
- The password for the next level is stored in the file data.txt and is the only line of text that occurs only once
- Command : sort 
    - sort lines of text files
    - Syntax : ``` sort data.txt ```

- **Note : To know more about sort use ``` man sort ```.**

- Command : uniq 
    - report or omit repeated lines

- **Note : To know more about uniq use ``` man uniq ```.**

- Command used:
    - sort
    - uniq
- Example : ``` sort data.txt | uniq -u``` ( For Bandit8)

    
