* https://en.wikipedia.org/wiki/Secure_Shell

SSH is typically used to **log into a remote machine and execute commands**, but it also supports tunneling, forwarding TCP ports and X11 connections; it can transfer files using the associated SSH file transfer (SFTP) or secure copy (SCP) protocols. **SSH uses the client-server model**.

An SSH client program is typically used for establishing connections to an **SSH daemon** (like background Windows Service) accepting remote connections. 

**SSH is important in cloud computing** to solve connectivity problems, **avoiding the security issues of exposing a cloud-based virtual machine directly on the Internet**. An SSH tunnel can provide a secure path over the Internet, through a firewall to a virtual machine.

SSH provides a **secure channel over an unsecured network** in a client–server architecture, connecting an SSH client application with an SSH server. The protocol specification distinguishes between two major versions, referred to as SSH-1 and SSH-2. **The standard TCP port for SSH is 22**. SSH is **generally used to access Unix-like operating systems**, but it can also be used on Windows. Windows 10 uses **OpenSSH as its default SSH client**.

**SSH was designed as a replacement for Telnet** and for unsecured remote shell protocols such as the Berkeley rlogin, rsh, and rexec protocols. Those protocols send information, notably passwords, in plaintext, rendering them susceptible to interception and disclosure using packet analysis.

SSH uses **public-key cryptography** to authenticate the remote computer and allow it to authenticate the user, if necessary. There are several ways to use SSH; 

* one is to use automatically generated **public-private key pairs** to simply encrypt a network connection, 
* and then use **password authentication** to log on.

On Unix-like systems, the list of authorized public keys is typically stored in the **home directory of the user** that is allowed to log in remotely, in the file **~/.ssh/authorized_keys**

The **ssh-keygen** utility produces the public and private keys, always in pairs.


