### scheduler maintains sixteen queues
The scheduler maintains sixteen queues, one per priority level. Shown here is the initial queuing of processes as MINIX 3 starts up.

![](https://i.imgur.com/ZYRu81H.png)

### system startup, interrupts, or system calls
Restart is the common point reached after system startup, interrupts, or system calls. The most deserving process
(which may be and often is a different process from the last one interrupted) runs next. Not shown in this diagram are interrupts that occur while the kernel itself is running.

![](https://i.imgur.com/JlOa59d.png)

### interrupt
(a) How a hardware interrupt is processed. 
(b) How a system call is made.

![](https://i.imgur.com/tSAQco6.png)

### Interrupt processing hardware on a 32-bit Intel PC
In the figure, interrupt signals arrive on the various IRQ n lines shown at the right. The connection to the CPU's INT pin tells the processor that an interrupt has occurred. The **INTA** (interrupt acknowledge) signal from the CPU causes the controller responsible for the interrupt to put data on the system data bus telling the processor which service routine to execute. The interrupt controller chips are programmed during system initialization, when main calls `intr_init`.
The programming determines the output sent to the CPU for a signal received on each of the input lines, as well as various other parameters of the controller's operation. 

The data put on the bus is an **8-bit number**, used to index into a table of up to 256 elements. The MINIX 3 table has
56 elements. Of these, 35 are actually used; the others are reserved for use with future Intel processors or for future enhancements to MINIX 3. On 32-bit Intel processors this table contains **interrupt gate descriptors**, each of which is an 8-byte structure with several fields.

![](https://i.imgur.com/WeXYMyZ.png)

### Disk structures used for bootstrapping. 

(a) Unpartitioned disk. The first sector is the bootblock.   
(b) Partitioned disk. The first sector is the master boot record, also called masterboot.

![](https://i.imgur.com/3wc1LIf.png)


### Memory layout after MINIX 3 has been loaded from the disk into memory.

The kernel, servers, and drivers are independently compiled and linked programs, listed on the left. Sizes are
approximate and not to scale.

![](https://i.imgur.com/yIyJY2w.png)

### Makefile

Each directory in the source tree contains a file named Makefile which directs the operation of
the **UNIX-standard make utility**. The Makefile **controls compilation of files in its directory** and may
also **direct compilation of files** in one or more subdirectories. 

It can be summarized by saying that **make**:

* Manages efficient compilation of programs involving multiple source files. 
* Make assures that **all necessary files are compiled**. It tests previously compiled modules to see if they are up to date and recompiles any whose source files have been modified since the previous compilation. This **saves time by avoiding recompilation of files that do not need to be recompiled**. 
* Finally, make directs the **combination of separately compiled modules** into an executable program and may also
**manage installation of the completed program**.

### Creating the File and Running the Script

```
$ mkdir bin 
$ PATH=$PATH:$HOME/bin
$ echo echo Hello, World! > bin/hw
$ chmod +x bin/hw
$ hw
Hello, World!
```

### bash - Permanent PATH variable - Ask Ubuntu
  * Url:	https://askubuntu.com/questions/500775/permanent-path-variable

Commands are usually stored in directories named bin, and a user’s personal programs are stored in a
bin subdirectory in the $HOME directory. To create that directory, use this command:
```
mkdir bin 
```
Now that it exists, it must be added to the PATH variable:
```
PATH=$PATH:$HOME/bin
```
For this change to be applied to every shell you open, add it to a file that the shell will source when it is
invoked. This will be `.bash_profile, .bashrc, or .profile` depending on how bash is invoked. **These files**
**are sourced only for interactive shells, not for scripts**.

```
/root/.profile
/home/aozdemir/.profile
```
```
export PATH="$PATH:/usr/local/openresty/nginx/sbin"
```

if above not working
```
/etc/environment

PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/usr/local/openresty/nginx/sbin"
```

* * * 
### process table

![](https://i.imgur.com/CV3ABQC.png)

* * * 
### command line - How to execute a Bash script from Github? - Ask Ubuntu
* Url:	https://askubuntu.com/questions/992448/how-to-execute-a-bash-script-from-github
* Title:	GNU Wget 1.20 Manual
  * Url:	https://www.gnu.org/software/wget/manual/wget.html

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
$ sudo apt-get install nautilus
$ sudo -i nautilus

# current user, folder browsing
$ nautilus

It is an GUI way of navigating through directories with root access.
```

### How to open a file with “sudo”?
```
$ sudo gedit /etc/nginx/nginx.conf
```
### How to copy files via terminal?
* Title:	explainshell.com - cp(1) - copy files and directories
  * Url:	https://explainshell.com/explain/1/cp

```
$ sudo cp -i /home/levan/kdenlive/untitelds.mpg /media/sda3/SkyDrive/
$ sudo cp -i example.png /data
```

* Title:	cp - How do I copy folder with files to another folder in Unix/Linux? - Stack Overflow
  * Url:	https://stackoverflow.com/questions/14922562/how-do-i-copy-folder-with-files-to-another-folder-in-unix-linux

```
$ cp -R path_to_source path_to_destination/
$ cp -R /usr/qqq/ff/* /usr/qqq/ww/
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

### $ help set

```
help set
set: set [-abefhkmnptuvxBCHP] [-o option-name] [--] [arg ...]
    Set or unset values of shell options and positional parameters.
    
    Change the value of shell attributes and positional parameters, or
    display the names and values of shell variables.
    
    Options:
      -a  Mark variables which are modified or created for export.
      -b  Notify of job termination immediately.
      -e  Exit immediately if a command exits with a non-zero status.
      -f  Disable file name generation (globbing).
      -h  Remember the location of commands as they are looked up.
      -k  All assignment arguments are placed in the environment for a
          command, not just those that precede the command name.
      -m  Job control is enabled.
      -n  Read commands but do not execute them.
      -o option-name
          Set the variable corresponding to option-name:
              allexport    same as -a
              braceexpand  same as -B
              emacs        use an emacs-style line editing interface
              errexit      same as -e
              errtrace     same as -E
              functrace    same as -T
              hashall      same as -h
              histexpand   same as -H
              history      enable command history
              ignoreeof    the shell will not exit upon reading EOF
              interactive-comments
                           allow comments to appear in interactive commands
              keyword      same as -k
              monitor      same as -m
              noclobber    same as -C
              noexec       same as -n
              noglob       same as -f
              nolog        currently accepted but ignored
              notify       same as -b
              nounset      same as -u
              onecmd       same as -t
              physical     same as -P
              pipefail     the return value of a pipeline is the status of
                           the last command to exit with a non-zero status,
                           or zero if no command exited with a non-zero status
              posix        change the behavior of bash where the default
                           operation differs from the Posix standard to
                           match the standard
              privileged   same as -p
              verbose      same as -v
              vi           use a vi-style line editing interface
              xtrace       same as -x
      -p  Turned on whenever the real and effective user ids do not match.
          Disables processing of the $ENV file and importing of shell
          functions.  Turning this option off causes the effective uid and
          gid to be set to the real uid and gid.
      -t  Exit after reading and executing one command.
      -u  Treat unset variables as an error when substituting.
      -v  Print shell input lines as they are read.
      -x  Print commands and their arguments as they are executed.
      -B  the shell will perform brace expansion
      -C  If set, disallow existing regular files to be overwritten
          by redirection of output.
      -E  If set, the ERR trap is inherited by shell functions.
      -H  Enable ! style history substitution.  This flag is on
          by default when the shell is interactive.
      -P  If set, do not resolve symbolic links when executing commands
          such as cd which change the current directory.
      -T  If set, the DEBUG and RETURN traps are inherited by shell functions.
      --  Assign any remaining arguments to the positional parameters.
          If there are no remaining arguments, the positional parameters
          are unset.
      -   Assign any remaining arguments to the positional parameters.
          The -x and -v options are turned off.
    
    Using + rather than - causes these flags to be turned off.  The
    flags can also be used upon invocation of the shell.  The current
    set of flags may be found in $-.  The remaining n ARGs are positional
    parameters and are assigned, in order, to $1, $2, .. $n.  If no
    ARGs are given, all shell variables are printed.
    
    Exit Status:
    Returns success unless an invalid option is given.
```

### $ help readonly

```
help readonly
readonly: readonly [-aAf] [name[=value] ...] or readonly -p
    Mark shell variables as unchangeable.
    
    Mark each NAME as read-only; the values of these NAMEs may not be
    changed by subsequent assignment.  If VALUE is supplied, assign VALUE
    before marking as read-only.
    
    Options:
      -a	refer to indexed array variables
      -A	refer to associative array variables
      -f	refer to shell functions
      -p	display a list of all readonly variables or functions,
    		depending on whether or not the -f option is given
    
    An argument of `--' disables further option processing.
    
    Exit Status:
    Returns success unless an invalid option is given or NAME is invalid.
```
