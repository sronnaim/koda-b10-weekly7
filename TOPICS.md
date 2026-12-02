# Weekly 7 Topics

## Linux kernel vs distro

The Linux kernel is the one program that talks directly to the hardwares, the kernel acts as the engine, bridging computer programs to the hardware.

The Linux kernel cannot function by itself, it requires additional programs to actually make a whole system usefull. That is why people are packaging the Linux kernel with other programs to make one usefull operating system.

That packaging is what's called the Linux distribution (distro for short). A linux distro uses Linux kernel as the core engine, serving as the engine who controls interaction between programs and hardware.

## Linux Filesystem Hierarchy Standard

As the name suggests, it describes how **directories** and **files** are structured in a Linux operating systems. This answers all the question concerning file and directory organizations for developers and users alike.

The structure pretty much goes as such
![FHS](/assets/fhs.png)

## File and directory permission and ownership in Linux

Every file and directory in a Linux distro has an owner, a group, and a set of permissions that say who can do what.

`ls -l` shows the information about it which will show such text with a pattern that can be read as such:

![Ownership and permissions](/assets/permissions.png)

## Shell programs differences

A shell program lets you run commands and gets the operating system to run them. Most Linux distros are packaged with **bash** or Bourne Again Shell.

Differences between shell programs vary from aesthetics, functionalities, and POSIX compliance (a set of standards). Some differences listed below:

![Shell program differences](/assets//shell-comparison.png)

## SSH Encryption

The principle of SSH encryption is secure tunnel, it encrypts communication evens before authentication happened using X25519 key exchange.

After key exchange, authentication happens, we then can use simple symmetric authentication with password, or asymmetric one with a public and a private key.

The point of asymmetric authentication is to sign each request with a sign that the server can check it's authenticity with the public key.

## HTTP vs HTTPS

The only difference between them is that HTTPS requests are encrypted with TLS encryption.
