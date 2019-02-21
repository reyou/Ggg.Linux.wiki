* Title:	How to access a shared folder in VirtualBox? - Ask Ubuntu
  * Url:	https://askubuntu.com/questions/161759/how-to-access-a-shared-folder-in-virtualbox

* Title:	Virtualbox Guest Shared Folders (Partial Solution)
  * Url:	https://www.linuxliteos.com/forums/installing-linux-lite/virtualbox-guest-shared-folders-5548/

On a working system these two services should be running
```
(systemctl | grep vbox)
--------------------------
vboxadd-service.service
vboxadd.service
```

We need to start the additional service

```
sudo systemctl start vboxadd-service.service
sudo systemctl enable vboxadd-service.service
```
If user is NOT a member of vboxsf group they can be added to the group as follows:
```
sudo adduser scott vboxsf
```
If user is already a member of vboxsf group sharing should now be working:

```
/media/sf_Downloads/
```


* * * 

### Ggg.VirtualBox.Resize.ps1
https://github.com/reyou/Ggg.Linux/blob/master/utilities/Ggg.VirtualBox.Resize.ps1

* Title:	How to resize a virtualbox VDI disk under windows | derekmolloy.ie
  * Url:	http://derekmolloy.ie/resize-a-virtualbox-disk/

You need to use GParted for this. 
Go to   
http://gparted.sourceforge.net/livecd.php   
https://gparted.sourceforge.io/download.php  
and download a GParted Live on CD ISO file. 

In “VirtualBox” Create a new virtual machine, 
as in Figure 1, and call it “Linux GParted” with 
Type: “Linux” and 
Version “Linux 3.8” or whatever version. 
Choose “Do not add a Hard Drive” and ignore the warning.

Pick your “GParted (Powered Off)” virtual machine and press “Settings”. 
Choose “Storage” and under “Controller: IDE Controller” add a new CD/DVD device. 
Browse to the location of your GParted ISO file and select it. 
Your first item under “Controller: IDE” should be “gparted-live-XXX”. 
If you have a second “Empty” disk you can remove it. 

Then add the disk that you wish to resize under “Controller: SATA Controller”. 
At this point it should look like Figure 2, where HomeOfficeUbuntu is the 
“MyLinux.vdi” discussed above.

![](http://derekmolloy.ie/wp-content/uploads/2013/04/VirtualBox-Settings.png)

Press OK and start your GParted Virtual Machine and you should see it boot. 
Choose Gparted Live (Default settings). 
Choose all the default settings and your language of choice. 
Press 0 to start X and you should end up with a virtual machine running that looks 
something like the output in Figure 3.

You can see that there are 78.12GB unallocated and this is the space that we wish to 
allocate in my case to /dev/sda1 which is an ext4 filesystem and is 
currently 18.53GB in size.

However, my problem is that the extended partition and my linux-swap are blocking 
me from changing the size of my /dev/sda1/. 
So, unfortunately I have to delete and re-create them again. 
So, select the linux-swap and press “Delete” and /dev/sda2 
(or whatever your one is!) and press “Delete”. 
The press “Apply” as in Figure 5 below.

After applying the changes choose the /dev/sda1 partition and choose resize as in Figure 6, 
allowing enough space (“free space following” of 1023) for a new swap partition. 
It should say “Grow /dev/sda1 from 18.53GiB to 96.66GiB” and it may take a short while (~1 min). 
Hopefully you should get a “All operations successfully completed” message, as in Figure 6.

![resize partition](https://i.imgur.com/p7HwXBB.png)

Now, re-add your Linux Swap Space. 
Press on the unallocated space and right-click to 
“Created new Partition” -> choosing “Create as: Extended partition” as in 
Figure 7 below.

Press “+Add” and right-click the new “unallocated”  to Create a new partition. 
Choose as “Create as: Logical Partition” and underneath “File System: linux-swap” as in Figure 8.

Now press “+Add” and then “Apply” in the main window. 
Hopefully all changes are successfully applied and now my output looks like 
Figure 9 below.

You can now safely shut down this Live CD Virtual Machine.
Finally, boot your original “MyLinux” Virtual Machine and all should be in order, 
so that when you do a “df -k” you get the output as in Figure 10 below.

***
* User Manual
  * https://www.virtualbox.org/manual/
***
**You should develop in a Virtual Machine**
* https://gist.github.com/fideloper/2879466
***
Hyper-V Should be **disabled** to run on Windows.
***
![](https://i.imgur.com/xg3UxE6.png)
***
### Resize VirtualBox Image
[https://github.com/reyou/Ggg.Linux/blob/master/utilities/Ggg.VirtualBox.Resize.ps1](https://github.com/reyou/Ggg.Linux/blob/master/utilities/Ggg.VirtualBox.Resize.ps1)
***
