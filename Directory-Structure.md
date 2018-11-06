***
* https://www.howtogeek.com/117435/htg-explains-the-linux-directory-structure-explained/
***
![](https://www.howtogeek.com/wp-content/uploads/2012/06/image351.png)
***
The Filesystem Hierarchy Standard (FHS) defines the structure of file systems on 
Linux and other UNIX-like operating systems. However, Linux file systems also contain some 
directories that aren’t yet defined by the standard.
***
### / – The Root Directory
Everything on your Linux system is located under the / directory, known as the root directory. You can think of the / directory as being **similar to the C:\ directory** on Windows – but this isn’t strictly true, as **Linux doesn’t have drive letters**. While another partition would be located at D:\ on Windows, this other partition would appear in another folder under / on Linux.

### /bin – Essential User Binaries
The /bin directory contains the **essential user binaries (programs) that must be present when the system is mounted in single-user mode**. Applications such as **Firefox** are stored in **/usr/bin**, while **important system programs and utilities** such as the **bash shell** are located in **/bin**. The **/usr** directory may be stored on another partition – placing these files in the /bin directory ensures the system will have these important utilities even if no other file systems are mounted. The **/sbin** directory is similar – it contains essential system administration binaries.

### /boot – Static Boot Files
The /boot directory contains the **files needed to boot the system** – for example, the GRUB boot loader’s files and your Linux kernels are stored here. The boot loader’s configuration files aren’t located here, though – they’re in **/etc** with the other configuration files.

### /cdrom – Historical Mount Point for CD-ROMs
The /cdrom directory isn’t part of the FHS standard, but you’ll still find it on Ubuntu and other operating systems. It’s a temporary location for CD-ROMs inserted in the system. However, **the standard location for temporary media is inside the /media directory**.

### /dev – Device Files
**Linux exposes devices as files**, and the /dev directory contains a number of special files that represent devices. These are not actual files as we know them, but they appear as files – for example, **/dev/sda** represents the **first SATA drive in the system**. If you wanted to partition it, you could start a **partition editor** and tell it to edit **/dev/sda**.









