> [Wiki](Home) ▸ Setting Up Git

# Setting up Git #

First you should head over to the [Git download page](https://git-scm.com/downloads), then download and install the **Git command line interface**.

If you really, really don't want to use the command line interface, you can get [a graphical interface for Git from GitHub](https://desktop.github.com/).<br>
You don't need to read any more of this tutorial.

Otherwise, once you've downloaded and installed Git, open up **Git Bash**.

## Git Bash ##
Now, if you've not used a command line interface before, this might look quite scary.<br>

[[http://i.imgur.com/pUsKh8W.png|alt=Git Bash Window]]

### The basics ###
When entering commands, type in the command and press **enter** to submit it.<br>
Git Bash puts a **$** at the start of each line to indicate it has finished the previous command and is ready for input.

To configure Git, you will need to enter the following commands one-at-a-time.<br>
Make sure to add YOUR_GITHUB_EMAIL_HERE and YOUR_NAME_HERE.
* git config --global user.email "YOUR_GITHUB_EMAIL_HERE"
* git config --global user.name "YOUR_NAME_HERE"
* git config --global core.askpass ''

_The last line disables a pop-up box whenever you need to enter your GitHub credentials and instead allows you to just enter it through Git Bash._

[[http://i.imgur.com/QDcG8ky.png|alt=Configure Git Bash]]
<br><br>

**If you want to use Git Bash as little as possible, you can use your operating system's native file manager (e.g. "explorer" in windows) and just use Git Bash for Git-related things.<br>
You don't need to read any more of this tutorial.**

Otherwise, continue reading!
<br><br>

## How to get around in Git Bash ##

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