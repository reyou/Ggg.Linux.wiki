***
The apt command is a powerful command-line tool, which works with Ubuntu's **Advanced Packaging Tool**
(APT) performing such functions as installation of new software packages, upgrade of existing software
packages, updating of the package list index, and even **upgrading the entire Ubuntu system**.
***

```
How do I search for available packages from the command-line?
https://askubuntu.com/questions/160897/how-do-i-search-for-available-packages-from-the-command-line

apt 1.2.24 (amd64)
Usage: apt [options] command

apt is a commandline package manager and provides commands for
searching and managing as well as querying information about packages.
It provides the same functionality as the specialized APT tools,
like apt-get and apt-cache, but enables options more suitable for
interactive use by default.

Most used commands:
  list - list packages based on package names
  search - search in package descriptions
  show - show package details
  install - install packages
  remove - remove packages
  autoremove - Remove automatically all unused packages
  update - update list of available packages
  upgrade - upgrade the system by installing/upgrading packages
  full-upgrade - upgrade the system by removing/installing/upgrading packages
  edit-sources - edit the source information file

See apt(8) for more information about the available commands.
Configuration options and syntax is detailed in apt.conf(5).
Information about how to configure sources can be found in sources.list(5).
Package and version choices can be expressed via apt_preferences(5).
Security details are available in apt-secure(8).
                                        This APT has Super Cow Powers.
//=============================================================================
https://askubuntu.com/questions/17823/how-to-list-all-installed-packages
How to list all installed packages
apt list --installed
//=============================================================================
apt search gitkraken
apt show gitkraken
apt list --upgradable
apt list --upgradable | grep server
//=============================================================================
```
***