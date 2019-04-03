### Find (and kill) all processes listening on a port - Today I Learned
  * Url:	https://til.hashrocket.com/posts/e4c8c665a8-find-and-kill-all-processes-listening-on-a-port

```
$ sudo lsof -n | grep LISTEN
$ sudo lsof -n -i4TCP:8080 | grep LISTEN
$ lsof -n -i4TCP:8080 | grep LISTEN | awk '{ print $2 }' | xargs kill
```

### Loopback Interface

* Title:	Understanding the Loopback Interface - TechLibrary - Juniper Networks
  * Url:	https://www.juniper.net/documentation/en_US/junos/topics/concept/interface-security-loopback-understanding.html

The loopback interface is identified by the system as lo and has a default IP address of 127.0.0.1. It can be
viewed using the ifconfig command.

```
ifconfig lo

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 1081353  bytes 366423839 (366.4 MB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 1081353  bytes 366423839 (366.4 MB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```
* * * 
### DNS Client Configuration
### /etc/resolv.conf
If you require DNS for your temporary network configuration, you can add DNS server IP addresses in
the file `/etc/resolv.conf` . In general, editing `/etc/resolv.conf` **directly is not recommended**, but this
is a temporary and non-persistent configuration. 

```
nameserver 8.8.8.8
nameserver 8.8.4.4
```

* * *
### Network Configuration
* https://www.tecmint.com/linux-network-configuration-and-troubleshooting-commands/

### $ route

````
route
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
default         _gateway        0.0.0.0         UG    100    0        0 enp0s3
10.1.1.0        0.0.0.0         255.255.255.0   U     0      0        0 cbr0
10.24.128.0     0.0.0.0         255.255.248.0   U     100    0        0 enp0s3
10.61.142.0     0.0.0.0         255.255.255.0   U     0      0        0 lxdbr0
10.211.55.0     0.0.0.0         255.255.255.0   U     0      0        0 lxdbr1
172.17.0.0      0.0.0.0         255.255.0.0     U     0      0        0 docker0
192.168.122.0   0.0.0.0         255.255.255.0   U     0      0        0 virbr0
````

### $ cat /etc/network/interfaces 

````
# interfaces(5) file used by ifup(8) and ifdown(8)
auto lo
iface lo inet loopback
````

### Ethernet Interface Settings

````
$ sudo apt install ethtool
$ sudo ethtool eth0
````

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
