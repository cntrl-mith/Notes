---
aliases:
- 
draft: true
tags:
- Linux
---
## C2
### Shell Basics

- *shell prompt:* string displayed when waiting for user input
	- `$` for regular users
	- `#` for superuser
- Basic Command Syntax: *command options arguments*
	- *command:* name of the program to run
	- *options:* adjusts the behaviour of the command
	- *arguments:* targets for the command to work on
### Login to a Local System
- *Terminal*: Text-based interface that prints output and accepts input to a [[Shell]] session.
- *Physical Console*: Hardware keyboard and display for input and output.
	- Supports multiple virtual consoles.
- *Virtual Consoles*: One of multiple logical consoles that can each support an independent login session.
	- Switch between them using `Ctrl + Alt + F1-F6`.
	- Most run a terminal providing a *text* login prompt, you get the shell prompt after logging in.
	- Computer might provide a *graphical* login prompt, but most sysadmins don't because servers can use the **resources** more effectively elsewhere & users  don't log into servers as a desktop workspace.
- *headless server*: doesn't have a keyboard and display permanently attached
	- saves space and expense
	- admins may login through *serial console*
	- most of the time accessed over the network using **Virtual Network Computing (VNC)** that runs graphical interface
	- many are **virtual machines** or running as public/private **cloud instances**
- *Serial Console*: runs on a serial port connected to a networked console server for remote access
### Login TO a Remote SYstem
- Most commonly done using [[Configuring Secure Remote Access#SSH Operation|SSH]].
- Some systems use *public key authentication* instead of passwords for SSH.
- *Public Key Authentication*: users login with **private key**, which matches with the public key already set up
	- Login Command: `ssh -i {private key file} {matching public key}`
	- Ensure the private key can *only* be read by the owner fo the file using `chmod 600 {private key file}`.
	- Users can also configure private keys to be tried *automatically*.
- Logging out done using `exit` or `Ctrl + D`.

>[!Info] SSH Remote Host Authentication
>When connecting to a remote host with `ssh`, the remote host sends its host key, which the `ssh` command compares against saved host keys to ensure it's not changed.
>
>An **interceptor attack** is when someone's pretending to be the host to hijack the connection.
>
>If the local machine doesn't have a saved host key (like when it's new), it'll senda **warning**:
>``` 
>The authenticity of host 'remotehost (192.0.2.42)' can't be established. ECSDA key finger print is ----. 
>Are you sure you want to continue connecting (yes/no)? 
>```
>Choosing to continue means the remote host key is saved, and you shouldn't see the message in the future.
>
>If the local machine *does* have a saved host key and it doesn't match, the connection is automatically closed with a warning.

## gnome dESKTOP eNVIRONMENT
- *desktop environment*: Graphical user interface on a Linux system.
	- RHEL 9's (and many other distros') default desktop environment is **GNOME 40**.
- *workspaces*: separate desktop screens with different app windows
	- used to organise open apps
## Execute Commands
- type more than one command using `;`
  `cmd1 ; cmd 2`
- press `tab` to autocomplete commands, pressing `tab` again executes the command
- most commands have a `--help` option
- long commands become hard to read; prevent this by typing **multi-line** commands with `\`
- `useradd` adds users
- `Esc + .` or `Alt + .` copies the last argument of previous commands
	- hold down `Alt` and press `.` repeatedly to quickly cycle through.

>[!Example] Multiline Command
>``` 
>head -n 3 \
>/usr/share/dict/words \
>/usr/share/dict/linux.words
>```

## Edit the Command Line

| Shortcut           | Description                                       |
| ------------------ | ------------------------------------------------- |
| Cntrl + A          | jump to *beginning*                               |
| Cntrl + E          | jump to the *end*                                 |
| Cntrl + U          | clear from cursor to the *beginning*              |
| Cntrl = K          | clear from cursor to the *end*                    |
| Cntrl + LeftArrow  | jump to the *beginning* of the *previous* word    |
| Cntrl + RightArrow | jump to the *end* of the *next* word              |
| Cntrl + R          | search the history list of commands for a pattern |

