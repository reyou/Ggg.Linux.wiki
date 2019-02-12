
* * * 

* Title:	Ubuntu Manpage: lshw - list hardware
  * Url:	http://manpages.ubuntu.com/manpages/bionic/man1/lshw.1.html

````
$ sudo lshw 
$ sudo lshw -class network
````
***

### Ethernet Interfaces
Ethernet interfaces are identified by the system using the naming **convention of ethX**, where X represents a
numeric value. The **first Ethernet interface is typically identified as eth0**, the second as eth1, and all others
should move up in numerical order.

````
$ ifconfig
$ ifconfig -a
$ ifconfig -a | grep eth
````

* Title:	15 Useful "ifconfig" Commands to Configure Network Interface in Linux
  * Url:	https://www.tecmint.com/ifconfig-command-examples/
