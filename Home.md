### command line - How to execute a Bash script from Github? - Ask Ubuntu
* Url:	https://askubuntu.com/questions/992448/how-to-execute-a-bash-script-from-github

Here's an example with clarifications:

```
$ wget -O - https://raw.githubusercontent.com/<username>/<project>/<branch>/<path>/<file> | bash
```

### Adding trusted root certificates to the server
  * Url:	https://manuals.gfi.com/en/kerio/connect/content/server-configuration/ssl-certificates/adding-trusted-root-certificates-to-the-server-1605.html

```
$ sudo cp /home/ggguser/Downloads/kubernetes-local.crt /usr/local/share/ca-certificates/
$ sudo update-ca-certificates

Updating certificates in /etc/ssl/certs...
1 added, 0 removed; done.
Running hooks in /etc/ca-certificates/update.d...

Adding debian:kubernetes-local.pem
done.
done.
```

### bash if statements

* https://ryanstutorials.net/bash-scripting-tutorial/bash-if-statements.php

```
$ test 001 = 1
$ echo $?
1

```
```
if [ $1 -gt 100 ]
then
echo Hey that\'s a large number.
pwd
fi

date
```
```
Operator	Description
! EXPRESSION	The EXPRESSION is false.
-n STRING	The length of STRING is greater than zero.
-z STRING	The lengh of STRING is zero (ie it is empty).
STRING1 = STRING2	STRING1 is equal to STRING2
STRING1 != STRING2	STRING1 is not equal to STRING2
INTEGER1 -eq INTEGER2	INTEGER1 is numerically equal to INTEGER2
INTEGER1 -gt INTEGER2	INTEGER1 is numerically greater than INTEGER2
INTEGER1 -lt INTEGER2	INTEGER1 is numerically less than INTEGER2
-d FILE	FILE exists and is a directory.
-e FILE	FILE exists.
-r FILE	FILE exists and the read permission is granted.
-s FILE	FILE exists and it's size is greater than zero (ie. it is not empty).
-w FILE	FILE exists and the write permission is granted.
-x FILE	FILE exists and the execute permission is granted.

```

### Piping
* Title:	User Input - Bash Scripting Tutorial
  * Url:	https://ryanstutorials.net/bash-scripting-tutorial/bash-input.php

Bash accomodates piping and redirection by way of special files. Each process gets it's own set of files (one for STDIN, STDOUT and STDERR respectively) and they are linked when piping or redirection is invoked. Each process gets the following files:

* STDIN - /proc/<processID>/fd/0
* STDOUT - /proc/<processID>/fd/1
* STDERR - /proc/<processID>/fd/2

To make life more convenient the system creates some shortcuts for us:

* STDIN - /dev/stdin or /proc/self/fd/0
* STDOUT - /dev/stdout or /proc/self/fd/1
* STDERR - /dev/stderr or /proc/self/fd/2

**fd** in the paths above stands for file descriptor.

### Special Variables
* Title:	Bash Scripting Tutorial - Variables
  * Url:	https://ryanstutorials.net/bash-scripting-tutorial/bash-variables.php

There are a few other variables that the system sets for you to use as well.

```
$0 - The name of the Bash script.
$1 - $9 - The first 9 arguments to the Bash script. (As mentioned above.)
$# - How many arguments were passed to the Bash script.
$@ - All the arguments supplied to the Bash script.
$? - The exit status of the most recently run process.
$$ - The process ID of the current script.
$USER - The username of the user running the script.
$HOSTNAME - The hostname of the machine the script is running on.
$SECONDS - The number of seconds since the script was started.
$RANDOM - Returns a different random number each time is it referred to.
$LINENO - Returns the current line number in the Bash script.
```

### How to run Visual Studio Code as root, VSCode, vs code
* https://askubuntu.com/questions/803343/how-to-run-visual-studio-code-as-root

```
$ sudo code --user-data-dir="~/.vscode-root"
```

### root folder access via gui
* https://askubuntu.com/questions/422950/root-folder-access-via-gui

```
$ sudo -i nautilus

It is an GUI way of navigating through directories with root access.
```

### How to open a file with “sudo”?
```
$ sudo gedit /etc/nginx/nginx.conf
```
### How to copy files via terminal?
```
$ sudo cp -i /home/levan/kdenlive/untitelds.mpg /media/sda3/SkyDrive/
$ sudo cp -i example.png /data
```

### How to open a folder in linux via terminal? 
Opening current folder
```
$ nautilus .
$ nautilus folder1
```

***
### Help
```
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 18.04.1 LTS
Release:        18.04
Codename:       bionic
```
***
```
GNU bash, version 4.3.48(1)-release (x86_64-pc-linux-gnu)
These shell commands are defined internally.  Type `help' to see this list.
Type `help name' to find out more about the function `name'.
Use `info bash' to find out more about the shell in general.
Use `man -k' or `info' to find out more about commands not in this list.

A star (*) next to a name means that the command is disabled.

 job_spec [&]                                                                            history [-c] [-d offset] [n] or history -anrw [filename] or history -ps arg [arg...]>
 (( expression ))                                                                        if COMMANDS; then COMMANDS; [ elif COMMANDS; then COMMANDS; ]... [ else COMMANDS; ] >
 . filename [arguments]                                                                  jobs [-lnprs] [jobspec ...] or jobs -x command [args]
 :                                                                                       kill [-s sigspec | -n signum | -sigspec] pid | jobspec ... or kill -l [sigspec]
 [ arg... ]                                                                              let arg [arg ...]
 [[ expression ]]                                                                        local [option] name[=value] ...
 alias [-p] [name[=value] ... ]                                                          logout [n]
 bg [job_spec ...]                                                                       mapfile [-n count] [-O origin] [-s count] [-t] [-u fd] [-C callback] [-c quantum] [a>
 bind [-lpsvPSVX] [-m keymap] [-f filename] [-q name] [-u name] [-r keyseq] [-x keyseq>  popd [-n] [+N | -N]
 break [n]                                                                               printf [-v var] format [arguments]
 builtin [shell-builtin [arg ...]]                                                       pushd [-n] [+N | -N | dir]
 caller [expr]                                                                           pwd [-LP]
 case WORD in [PATTERN [| PATTERN]...) COMMANDS ;;]... esac                              read [-ers] [-a array] [-d delim] [-i text] [-n nchars] [-N nchars] [-p prompt] [-t >
 cd [-L|[-P [-e]] [-@]] [dir]                                                            readarray [-n count] [-O origin] [-s count] [-t] [-u fd] [-C callback] [-c quantum] >
 command [-pVv] command [arg ...]                                                        readonly [-aAf] [name[=value] ...] or readonly -p
 compgen [-abcdefgjksuv] [-o option]  [-A action] [-G globpat] [-W wordlist]  [-F func>  return [n]
 complete [-abcdefgjksuv] [-pr] [-DE] [-o option] [-A action] [-G globpat] [-W wordlis>  select NAME [in WORDS ... ;] do COMMANDS; done
 compopt [-o|+o option] [-DE] [name ...]                                                 set [-abefhkmnptuvxBCHP] [-o option-name] [--] [arg ...]
 continue [n]                                                                            shift [n]
 coproc [NAME] command [redirections]                                                    shopt [-pqsu] [-o] [optname ...]
 declare [-aAfFgilnrtux] [-p] [name[=value] ...]                                         source filename [arguments]
 dirs [-clpv] [+N] [-N]                                                                  suspend [-f]
 disown [-h] [-ar] [jobspec ...]                                                         test [expr]
 echo [-neE] [arg ...]                                                                   time [-p] pipeline
 enable [-a] [-dnps] [-f filename] [name ...]                                            times
 eval [arg ...]                                                                          trap [-lp] [[arg] signal_spec ...]
 exec [-cl] [-a name] [command [arguments ...]] [redirection ...]                        true
 exit [n]                                                                                type [-afptP] name [name ...]
 export [-fn] [name[=value] ...] or export -p                                            typeset [-aAfFgilrtux] [-p] name[=value] ...
 false                                                                                   ulimit [-SHabcdefilmnpqrstuvxT] [limit]
 fc [-e ename] [-lnr] [first] [last] or fc -s [pat=rep] [command]                        umask [-p] [-S] [mode]
 fg [job_spec]                                                                           unalias [-a] name [name ...]
 for NAME [in WORDS ... ] ; do COMMANDS; done                                            unset [-f] [-v] [-n] [name ...]
 for (( exp1; exp2; exp3 )); do COMMANDS; done                                           until COMMANDS; do COMMANDS; done
 function name { COMMANDS ; } or name () { COMMANDS ; }                                  variables - Names and meanings of some shell variables
 getopts optstring name [arg]                                                            wait [-n] [id ...]
 hash [-lr] [-p pathname] [-dt] [name ...]                                               while COMMANDS; do COMMANDS; done
 help [-dms] [pattern ...]                                                               { COMMANDS ; }
```
***

#### Ubuntu Version 
```
lsb_release -a 
```

### Computer Info
* https://www.tecmint.com/commands-to-collect-system-and-hardware-information-in-linux/  

There are many other ways you can use to obtain information about your system hardware components. 
Most of these commands use files in the **/proc** directory to extract system information.

The **/proc** directory is a strange beast. It doesn't really exist, yet you can explore it. Its zero-length files are neither binary nor text, yet you can examine and display them. This special directory holds all the details about your Linux system, including its kernel, processes, and configuration parameters. 

**Linux System Information**
```
$ uname --help
$ uname -a
```
**Linux System Hardware Information**
```
$ sudo lshw
$ sudo lshw -short
$ sudo lshw -html > lshw.html
$ lscpu
```
**Linux Block Device Information**
Block devices are storage devices such as hard disks, flash drives etc. lsblk command is used to report information about block devices as follows.

```
$ lsblk
$ lsblk -a
$ lsusb
$ lsusb -v
```

**PCI Devices Information**
```
$ lspci
$ lspci -t
$ lspci -v
```

**SCSI Devices Information**
To view all your scsi/sata devices, use the lsscsi command as follows. 
If you do not have lsscsi tool installed, run the following command to install it.
```
$ sudo apt-get install lsscsi
$ lsscsi
$ lsscsi -s
```

**SATA Devices**
You can find some information about sata devices on your system as follows using the hdparm utility. 
In the example below, I used the block device /dev/sda1 which the harddisk on my system.
```
$ sudo hdparm
$ sudo hdparm /dev/sda1
$ sudo hdparm -g /dev/sda1
```

### Linux File System Information
Url:	https://explainshell.com/explain/1/df

```
$ sudo fdisk
$ sudo fdisk -l

# Shows the amount of disk space used and available on Linux file systems.
$ sudo df
$ sudo df -H

# Display the amount of disk space used by the specified files and for each subdirectory
$ sudo du 

# Show disk space usage information for a btrfs based mount point/file system
$ btrfs fi df /device/
```

**Hardware Components**
```
$ sudo dmidecode 
$ sudo dmidecode -t
$ sudo dmidecode -t memory 
```

### Restart 
```
$ sudo reboot
$ sudo poweroff
```

### Network Configuration
* https://www.tecmint.com/linux-network-configuration-and-troubleshooting-commands/
