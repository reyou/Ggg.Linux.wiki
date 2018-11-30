### Install and Uninstall 
https://docs.docker.com/install/linux/docker-ce/ubuntu/  
Older versions of Docker were called docker or docker-engine. If these are installed, uninstall them:
```
$ sudo apt-get remove docker docker-engine docker.io
$ sudo apt-get update
$ sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    software-properties-common
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
$ sudo apt-key fingerprint 0EBFCD88
$ sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
$ sudo apt-get update
$ sudo apt-get install docker-ce
$ sudo docker run hello-world
```

### VirtualBox Shared Clipboard not working in Ubuntu
https://askubuntu.com/questions/533071/virtualbox-4-12-shared-clipboard-not-working-in-ubuntu14-04  

```
$ sudo apt-get install virtualbox-guest-dkms
$ sudo reboot
```

***
### Automatic Updates
The **unattended-upgrades** package can be used to automatically install updated packages, and can be
configured to update all packages or just install security updates. First, install the package by entering the
following in a terminal:

```
$ sudo apt install unattended-upgrades
```

To configure unattended-upgrades, edit **/etc/apt/apt.conf.d/50unattended-upgrades** and adjust the
following to fit your needs: https://help.ubuntu.com/community/AutomaticSecurityUpdates

The results of unattended-upgrades will be logged to **/var/log/unattended-upgrades** 

Another useful package is apticron. **apticron will configure a cron job to email an administrator information**
**about any packages on the system that have updates available**, as well as a summary of changes in each
package.
http://manpages.ubuntu.com/manpages/trusty/man1/apticron.1.html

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
