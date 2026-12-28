---
aliases:
  - 
draft: false
tags:
  - SNA
  - Linux
  - Linux_Commands
---
## File System Commands
| Commands                | Description                                        |
| ----------------------- | -------------------------------------------------- |
| `cd {directory}`        | Change directory.                                  |
| `pwd`                   | Prints the absolute path of the working directory. |
| `ls`                    | Lists directory contents.                          |
| `mkdir {new directory}` | Creates directories.                                |
| `mv {directory/file}`   | move or rename files                               |
| `cp {target} {copy}`                    | copying files                                      |
| `rm`                    | remove files                                       |
| `touch {file}`          | create new file                                    |
| `in`                    | create shortcuts to other files                    |
### Change Directory
`cd {directory}` changes the current working directory.
No arguments defaults to the **home directory**. Prompt displays the tilde `~` when current directory is the home directory.

The arguments can be [[Linux File System#Absolute Path|absolute path]] or [[Linux File System#Relative Path|relative path]]. 

`cd -` or changes to the *previous* directory; the directory you were just at. This doesn't stack, so repeatedly typing `cd -` just switches you between two directories.

`cd ..` moves up one level to the parent directory.
`cd ../..` moves up *two* levels, `cd ../../..` moves up *three* levels, so on and so forth until it reaches the **root** where it has no effect.

Use `./` or just `.` as shorthand for the **current** directory.
For instance, if there's a directory named `fred` in the current directory, `cd ./fred` changes to that directory inside the current directory.
### List
`ls` lists the contents of a specified directory, the working directory if none is given.

`ls -R` means **recursive**, including the contents of subdirectories.

`ls -a` displays **all files**, including hidden ones.

`ls -l` displays files in a **long list format**, displaying:
- file permissions
- number of hard links
- owner
- size
- last modified time
- file
``` 
rwx rwx r-x 1 Ali student 0 Sep 26 12:25 test
```
`ls -la` combines to display all files in long list format.
```
```
Remember that the top two listing are the [[Linux File System#. and .. Directories|special directories]].
### Touch
`touch` **updates the timestamp** of a file to the current date and time without otherwise modifying it.
**Creates** an empty file if it doesn't exist.
### Make Directories
`mkdir` creates directories, created multiple directories by delimitng with spaces.
```
mkdir directory1 directory2 directory3
```
`mkdir -p` (*parent*) creates the parent directory for the directories you create. In the example below, `-p` allows us to create the parent directory Thesis for three folders.
``` 
mkdir -p Thesis/Chapter1 Thesis/Chaper2 Thesis/Chapter3
ls Thesis
Chapter1 Chapter2 Chapter3
```
>[!Warning] Dangers of -p
>Spelling mistakes with -p can create unintended directories without error messages.
>
>Imagine that we're trying to create a subdirectory in Videos called Watched, but accidentally omitted the s.
>``` 
>mkdir Video/Watched
>```
>The command fails to execute because the directory Video doesn't exist, but if we'd used -p, then the command would've executed with no error message.

### Copying Files and Directories
`cp` is used to copy files in the current directory. It doesn't copy directories by default.

To copy files to a *specific* directory, the 2nd argument should be the target directory; the copied files retain their original names. If a file with the same name already exists, it is **overwritten**.

## Others

| Commands                      |         Description                                                         |
| ----------------------------- | ---------------------------------------------------------------- |
| `clear`                       | clear the terminal                                               |
| `cat`                         | display the file contents                                        |
| `echo`                        | print the command argument                                       |
| `less`                        | display paged outputs                                            |
| `man`                         | manual pages for a description of what a command does            |
| `uname`                       | get basic info about the OS                                      |
| `whoami`                      | get the active username                                          |
| `tar`                         | extract and compress files                                       |
| `grep`                        | search for a string within an output                             |
| `head`                        | return specified number of lines from the *start* of a file      |
| `tail`                        | return specified number of lines from the *end* of a file        |
| `diff`                        | find the difference between two files                            |
| `cmp`                         | compare two files to see if they're identical                    |
| `comm`                        | combination of `diff` and `cmp`                                  |
| `sort`                        | sort the contents of a file while outputting                     |
| `export`                      | export environmental variables                                   |
| `zip`                         | zip files                                                        |
| `unzip`                       | unzip files                                                      |
| `ssh`                         | Secure Shell command                                             |
| `service`                     | start and stop services                                          |
| `ps`                          | display active processes                                         |
| `kill` and `killall`          | kill active processes via their process ID or name               |
| `df`                          | display disk filesystem information                              |
| `mount`                       | mount file systems                                               |
| `chmod`                       | change file permissions                                          |
| `chown`                       | granting ownership of files or folders                           |
| `ifconfig`                    | display network interfaces and IP addresses                      |
| `traceroute`                  | trace all the network hops to reach destination                  |
| `wget`                        | direct download files from the internet                          |
| `ufw`                         | firewall command                                                 |
| `iptables`                    | base firewall for all other firewall utilities to interface with |
| `apt`, `pacman`, `yum`, `rpm` | package managers depending on distribution                       |
| `sudo`                        | escalate privileges                                              |
| `cal`                         | view a command line calendar                                     |
| `alias`                       | create custom shortcuts for regularly-used commands              |
| `dd`                          | majorly used for creating bootable USB sticks                    |
| `whereis`                     | locate the binary, source, and manual pages of for a command     |
| `whatis`                      | find what a command is used for                                  |
| `top`                         | view active processes and their system usage                     |
| `useradd` and `usermod`       | add a new user or change existing user data                      |
| `passwd`                      | create or update passwords for existing users                    |
## Permission Level

| Command/Term | Description       | Purpose                                                                          | Authentication Method                                                 | User Role                                            |     |
| ------------ | ----------------- | -------------------------------------------------------------------------------- | --------------------------------------------------------------------- | ---------------------------------------------------- | --- |
| `su`         | switch user       | Temporarily switches to another user (defaults to root if none specified).       | Requires target user's password.                                      | Temporarily becomes the target user.                 |     |
| `sudo`       | superuser do      | Runs a single command as another user (usually root).                            | Requires the invoking user's password (configured in `sudoers` file). | Runs specific commands with elevated privileges.     |     |
| `sudoer`     | sudoer            | A user with permission to run `sudo` commands.                                   | Configured in the `/etc/sudoers` file.                                | Authorised to run commands with elevated privileges. |     |
| `sudo su`    | sudo to superuser | Combines `sudo` with `su` to to switch to the root user using `sudo` privileges. | Requires the invoking user's password (configured in `sudoers` file). | Temporarily becomes root, using `sudo` privileges.   |     |
| `root`       | root user         | The administrative superuser account with full access to all commands and files. | Logs in directly as root or uses `su`/ `sudo`.                        | Has unrestricted access to the system.               |     |