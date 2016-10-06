> [Wiki](Home) ▸ How to use Git Bash

# How to use Bash #

Git Bash is the command line interface for Git.<br>
The interface uses **linux commands**.

[[http://i.imgur.com/pUsKh8W.png|alt=Git Bash Window]]

When entering commands, type in the command and press **enter** to submit it.<br>
Some commands will print(write back) out response messages.

### Shell Prompt ###
Every time you enter (submit) a command, Git will output the **shell prompt**

[[http://i.imgur.com/fGZG77w.png|alt=Git Bash Shell Prompt]]

1. This is **your username**@**your computer name**. 
   1. Your username

### Paths (Locations) ###
Any command which takes a _path_ can take the **full location** to a file/directory, or a **relative location** i.e. the path to that file/directory from your current location.<br>
Full locations always start with **/**.

**Example**<br>
If I'm in the directory **/c/Users/Michael**, and there is a directory called **Documents**, the path to that directory could be:
* Documents
* ./Documents _(./ = current location)_
* /c/Users/Michael/Documents _(on Windows, this is the location C:/Users/Michael/Documents)_

**~** is a shorthand way of writing your home directory.<br>
E.g. ~/Documents for the user Michael on Windows is equivalent to /c/Users/Michael/Documents

To see where your home directory is, type the following commands one-at-a-time
* cd ~
* pwd


<br>
**Here are a few tips to help you get around.**
* **pwd** - Print Working Directory. This outputs your current location to the Git Bash window.
* **ls** - This lists the files and directories in your current location.
* **ls** _path_ - This lists the files and directories in the location _path_.
    * E.g. If I'm in /c/ and there is a directory called "Users", I could see the contents of that directory by typing:
    * ls Users
    * ls /c/Users
* **cd** _path_ - Change your current location to _path_
    * E.g. If I'm in /c/ and there is a directory called "Users", I could change my location to /c/Users by typing:
    * cd Users
    * cd /c/Users
* 