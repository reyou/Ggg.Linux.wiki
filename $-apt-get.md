* Title:	command line - What is the correct way to completely remove an application? - Ask Ubuntu
  * Url:	https://askubuntu.com/questions/187888/what-is-the-correct-way-to-completely-remove-an-application

```
$ sudo apt-get purge packagename 
$ sudo apt-get remove --purge packagename
$ sudo apt-get remove "^application.*"
```
will remove about everything regarding the package packagename, but not the dependencies installed with it on installation. Both commands are equivalent.

These commands,
```
# updates the locate database (index). **harmless**
$ sudo updatedb                  

# locates the file 'application'. **harmless**
$ sudo locate application        

# removes files/dirs recursively. **dangerous**.
$ sudo rm -rf (file/folder name) 
```
are completely outside the scope of the package management. Do not remove files belonging to packages without using the package manager! It will get confused and is the wrong way to do things.


***
* https://linux.die.net/man/8/apt-get
***
```
apt 1.2.24 (amd64)
Usage: apt-get [options] command
       apt-get [options] install|remove pkg1 [pkg2 ...]
       apt-get [options] source pkg1 [pkg2 ...]

apt-get is a command line interface for retrieval of packages
and information about them from authenticated sources and
for installation, upgrade and removal of packages together
with their dependencies.

Most used commands:
  update - Retrieve new lists of packages
  upgrade - Perform an upgrade
  install - Install new packages (pkg is libc6 not libc6.deb)
  remove - Remove packages
  purge - Remove packages and config files
  autoremove - Remove automatically all unused packages
  dist-upgrade - Distribution upgrade, see apt-get(8)
  dselect-upgrade - Follow dselect selections
  build-dep - Configure build-dependencies for source packages
  clean - Erase downloaded archive files
  autoclean - Erase old downloaded archive files
  check - Verify that there are no broken dependencies
  source - Download source archives
  download - Download the binary package into the current directory
  changelog - Download and display the changelog for the given package

See apt-get(8) for more information about the available commands.
Configuration options and syntax is detailed in apt.conf(5).
Information about how to configure sources can be found in sources.list(5).
Package and version choices can be expressed via apt_preferences(5).
Security details are available in apt-secure(8).
This APT has Super Cow Powers.
```
***
#### What is the difference between apt-get update and upgrade?
https://askubuntu.com/questions/94102/what-is-the-difference-between-apt-get-update-and-upgrade  

You should first run update, then upgrade. Neither of them automatically runs the other.

**apt-get update** updates the list of available packages and their versions, but 
it does not install or upgrade any packages.

**apt-get upgrade** actually installs newer versions of the packages you have. 

After updating the lists, the package manager knows about available updates for the 
software you have installed. This is why you first want to update.
