---
aliases:
  - SSH
  - Telnet
draft: false
pothole: true
tags:
  - networking
---
## Secure Remote Access
Secure remote access is about allowing us safe access to an stuff from a ==remote location==.
## Telnet Operation
- TCP port 23
- **older**, outdated protocol
- uses ==unsecure plaintext transmission== of login authentication (password & username) and the data transmitted between the communicating devices, which threat actors monitoring packets can capture
## SSH Operation
- *secure shell* operation
- TCP port 22
- secure, ==encrypted== management connection to a remote device
### Verify the Switch Supports SSH
On the `show version` command, an IOS filename that has ==“k9”== supports cryptographic (encrypted) features and capabilities, so it can enable SSH. 

Alternatively, `show ip ssh` will be unrecognised if a switch doesn't support SSH.

![[Verify the Switch Supports SSH.png|600]]
### Configure SSH
Before configuring SSH, the switch must be minimally configured with a *unique hostname*, the correct *network connectivity settings*, and SSH support must be verified.

1. **Configure the IP domain**
   Configure the IP domain name of the network using `ip domain-name domain-name` global configuration mode command. 
2. **Generate RSA Key Pairs**
   Generating a key pair automatically enables SSH. Use global config mode command `crypto key generate rsa` to enable the SSH server on the switch and generate an RSA key pair.
3. **Configure User Authentication**
   SSH server can authenticate users *locally* or using an authentication server.
   For local, create a username & password pair using `username username secret password`.
4. **Configure the vty lines**
   Enable SSH on the vty lines using the `transport input ssh` line config mode command. Use the `line vty` global configuration mode command and then the `login local` line configuration mode command to ==require local authentication== for SSH connections from the local username database.
5. **Enable SSH version 2**
   Most Cisco devices start on **compatibility mode** by default (displayed as `SSH 1.99`), meaning it accepts SSH v1 and v2, as shown in `show ip ssh`.
   We can make it so it *requires* SSH version 2 using `ip ssh version 2`.
   See the difference in [[#SSH Version 1 vs Version 2]].

> [!Warning] Deleting the RSA Key Pair
To delete the RSA key pair, use the `crypto key zeroize rsa` global configuration mode command. After the RSA key pair is deleted, the SSH server is **automatically disabled**.
### Verify SSH is Operational
On a PC, an **SSH client** such as *PuTTY*, is used to connect to an SSH server. 
For example, assume the following is configured:
- SSH is enabled on switch S1
- Interface VLAN 99 (SVI) with IPv4 address 172.17.99.11 on switch S1
- PC1 with IPv4 address 172.17.99.21

Using a **terminal emulator**, initiate an SSH connection to the SVI VLAN IPv4 address of S1 from PC1.

When connected, the user is prompted for a username and password. After entering the correct combination, the user is connected via SSH to the command line interface (CLI) on the Catalyst 2960 switch.

![[Verify SSH is Operational.png|300]]

To display the **version and configuration data** for SSH on the device that you configured as an SSH server, use the `show ip ssh` command. In the example, SSH version 2 is enabled.

![[show ip ssh.png|600]]
### SSH Version 1 vs Version 2
**TLDR: SSH v2 is a completely revised rewrite of SSH v1 that provides a bunch of bugfixes and updates patching known weaknesses.** [^1]

#### Significant Advantages of V2 over V1
1. **Eavesdropping**
   SSHv1 is easier to decrypt, thus more vulnerable to eavesdroppers capturing traffic.
2. **DNS and IP Spoofing**
   SSH2 avoids such attacks by cryptographically authenticating the ==server identity==.
   
   In session establishment, the SSH client validates the server's host key against a local list of saved keys associated with server names & addresses. 
   
   If the key *mismatches*, then an immediate warning is issued.
1. **Man in the Middle Attack**
   Server-host authentication means that unless the attacker has the server's private host key, they can't successfully impersonate the server.
2. **Secure File Transfer Protocol (SFTP)**
   SSH2 adds SFTP, allowing users to conveniently and securely transfer files.
#### Exact Differences

|                             | SSH v2                                                                                                                    | SSH v1                                                                                                                                |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Protocol Separation         | **Separate** transport, authentication and connection protocols.                                                          | One **monolithic** protocol.                                                                                                          |
| Integrity Check             | Strong cryptographic integrity check.                                                                                     | Weak CRC-32 integrity check admits an **insertion attack** in conjunction with some bulk ciphers.                                     |
| Password Changing           | Supports password changing.                                                                                               | N/A                                                                                                                                   |
| Session Channel Number      | **Any number** of shell session channels per connection.                                                                  | **Exactly one** shell session channel per connection.                                                                                 |
| Cryptographic Negotiation   | **Full negotiation** of modular cryptographic and compression algorithms, including bulk encryption, MAC, and public-key. | Negotiates **only the bulk cipher**, all others are fixed.                                                                            |
| Direction                   | Encryption, MAC and compression and negotiated **separately** for each direction, with *independent* keys.                | The *same* algorithms & keys are used in **both** directions.                                                                         |
| Interoperabiltiy            | *Extensible* algorithm/protocol naming scheme allows local extensions while preserving interoperability.                  | *Fixed* enoding means you can't have interoperable additions.                                                                         |
| User Authentication Methods | 1. Public Key (DSA, RSA, OpenPGP)<br>2. Host-based<br>3. Password<br>(Rhosts dropped due to insecurity)<br>               | Supports a **wider variety**:<br>- Public Key (only RSA)<br>- Rhosts RSA<br>- Password<br>- Rhosts (rsh-style)<br>- TIS<br>- Kerberos |
| Server Key                  | **Diffie-Hellman** key-agreement ==removes the need== for a server key.                                                   | Server key used for forward secrecy on the session key.                                                                               |
| Public-key Certificates     | Supports public-key certificates.                                                                                         | N/A                                                                                                                                   |
| User Authentication Forms   | User authentication exchange is more *flexible*, and allows requiring **multiple** forms of authentication.               | Allows for **exactly one** form of authentication.                                                                                    |
| Host-based Authentication   | In principle **independent** of client network address, and so can work with proxying, mobile client, etc.                | Rhosts RSA is effectively **tied to client host address**, limitng usefulness.[^2]                                                    |
| Key Replacement             | Periodic replacement of session keys.                                                                                     | N/A                                                                                                                                   |

%%add in the SSH process, potentially move parts to a separate note for secure remote access%%

[^1]: [IP with Ease: SSH version 1 and 2 Detailed Comparison](https://ipwithease.com/cisco-ssh-version-1-and-2-detailed-comparison/)

[^2]: With rhosts RSA authentication, the user logs in based on the keys and its user-specific authentication.
