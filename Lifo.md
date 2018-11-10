
***
### dpkg 
is a package manager for Debian-based systems. It can **install, remove, and build packages**, but
unlike other package management systems, **it cannot automatically download and install packages** or their
dependencies.
https://help.ubuntu.com/lts/serverguide/dpkg.html.en
```
dpkg -l | grep docker
ii  docker-ce                                  18.06.1~ce~3-0~ubuntu                        amd64        Docker: the open-source application container engine
```

To list the files installed by a package, in this case the ufw package, enter:
```
dpkg -L ufw
```
***
Packages are normally in a **pre-compiled binary format**; thus installation is quick, and requires no compiling of software.
***
