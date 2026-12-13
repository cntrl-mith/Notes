---
aliases:
- 
draft: false
tags:
- CTF
---
## Capture the Flag (CTF) Definition
Gamification means applying the characteristics of *game elements* (score, badge, leadership etc.), often to a *non-game* context (like academic learning). CTFs are gamifications of cybersecurity often used for training.

A big reason CTFs are so popular specifically in cybersec is because most practical offensive security actions are straight up **illegal**. CTFs are a ==hands-on== way to learn and sharpen skills without getting the Najib treatment.

CTFs also tend to challenge teams of people, typically of 3-5 members though it can be unlimited.

- **advantages:**
	- builds critical thinking skills
	- shows tenacity and passion to future employers
	- competing with a group shows teamwork
	- an environment that encourages experimenting and failure
- **explore:**
	- Top 10 CTF (Capture The Flag) Websites https://www.youtube.com/watch?app=desktop&v=tlEZgOVDKY8
	- https://ctftime.org/ctf-wtf/: a special kind of information security competition. (lab)
	- https://ctf101.org/: learn about different tools used for each category 
	- https://ctfd.io/whats-a-ctf/: a kind of computer security competition
- **videos:**
	- https://www.youtube.com/watch?v=8ev9ZX9J45A
	- https://www.youtube.com/watch?v=uNV74WOBswQ
### CTF Formats
CTF formats broadly fall into two categories.

**Jeopardy-style CTFs** provide a bunch of different challenges that requires us to find a **flag** (a string of words) to solve, which serves as proof that we hacked the system. 

The challenges vary in categories and difficulty. Higher difficulties yield more points. They usually have a title, description (both of which can give **hints**) and a file to download or link to go to.

For example, a CTF challenge called *SHA1lCode* has something to do with SHA1 hashes and shellcode, maybe writing shellcode in the form of sha1 hashes.

**Attack-Defense CTFs** also have flags as proof of hacks, but instead of solving challenges, teams compete against each other by attempting to hack into the other's systems and **steal their flags** while preventing the enemy team from doing the same.

**TLDR: Jeopardy is PVE while attack-defense is PVP.**
## CTF Rules
- no flag sharing
- CTF Rules - Ph0wn CTF
- Code of Conduct - Ph0wn CTF
## CTF Categories

|                        | Crypto            | Web Vuln             | Reverse Engineering                                                  | Pwn                                           | Forensics                           |
| ---------------------- | ----------------- | -------------------- | -------------------------------------------------------------------- | --------------------------------------------- | ----------------------------------- |
| (Typically) gives you: | Encrypted Text.   | URL to a website.    | Executable.                                                          | Executable, ip address and port.              | Static data files.                  |
| Task                   | Decrypt the text. | Exploit the webpage. | Understand the implemented algorithm & deduce the correct input key. | Develop an exploit to use against the server. | Obtain hidden piece of information. |

### Cryptography
About solving encrypted text. Ranges from simple self-made ciphers or weak random generators to really advanced and mathematical stuff.
### Web Vulnerabilities
You get a URL to a website, and must exploit the webpage to gain the flag.
### Reverse Engineering
Usually comes with an **executable** (local program) that implements an algorithm to check an input key. Finding the correct key, which is often already the correct flag, solves it.

SO we need to be able to ==understand the implemented algorithm== behind the program to deduce the correct input key.
### Binary Exploitation (PWN)
Also comes with an **executable**, but it comes with an **ip address** and **port** of a server running this program.

We have to figure out the *vulnerability* in the program and how to exploit it to gain remote code execution. We ==develop our exploit locally== then use it against the server, like custom making a key to fit a lock. If successsful, we'll be able to get the flag from the server.

Can range from simple *buffer overflows* to advanced *heap fengshui* stuff.
### (Computer + Network) Forensics
Any challenge that involves examining & processing a **hidden piece of information** out of static data files (non-executables).[^1]
## CTF Resources
For beginners:
- https://tryhackme.com/
- https://picoctf.org/
- Hack The Box: Hacking Training For The Best | Individuals & Companies
- https://ctflearn.com/
- CTF 101
- John Hammond – YouTube
- Recommended Tools for CTF – HU Cybersecurity Center (hucerc.com)
- SKR CTF (Malaysian based)
- CTFtime.org / All about CTF (Capture The Flag) 
## CTF Strategies
- Analysis and Exercises for Engaging Beginners in Online CTF Competitions for Security Education 
- New Approaches to Cybersecurity Education: CTF 101 Elective
# Lecturer's Add-Ons
- CTF is a fairly rare module, with APU apparently being the only university to implement it in Malaysia.
- Attempt CTFs every day, do a different type each day (Monday cryptography, Tuesday web vuln etc.)
- Do *only* these categories of CTF for now. Other categories like General Skills, AI and Blockchain are less important for the module and cybersecurity.
- Perform **write-ups** after solving CTFs, make them short bullet-points. Feel free to do them in other languages.

[^1]: https://trailofbits.github.io/ctf/forensics/
