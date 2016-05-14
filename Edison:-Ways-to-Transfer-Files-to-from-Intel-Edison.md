All of the integrated environments of the Intel Edison will copy your executable from your development PC to the Intel Edison. If you want to develop outside of these environments, however, you will have to copy the code over yourself. Here are several solutions that don't involve creating a custom flash image.

#Prerequisite:
Given an access the Edison console through USB

##Wired:
- Windows. [Using Windows FileExplorer and mounting of flash partition at Edison](https://github.com/intelmakers/GETTING-STARTED/wiki/File-transfer-using-Edison-flash-drive)


##Wifi-based:

- [Linux/OsX. SCP](https://github.com/intelmakers/GETTING-STARTED/wiki/Edison:-file-transfer-with-SCP)
- [Windows. SCP+cygwin] On windows you can use the exact same syntax as at Linux if you have cygwin installed
- [Windows. WinSCP] [WinSCP](https://winscp.net/eng/docs/guide_install) allows file transfer using graphical drag-and-drop interface.





The below is To Be Edited
##SSHFS

For me, the best option is SSHFS. SSHFS mounts the remote directory structure in a local user space file system. SSHFS allows you to view the remote file system using your local tools. For example, you can simple use cp and mv to copy and move files around in the local directory and SSHFS will mirror those moves remotely for you using SCP transparently.

You only need ssh access on the remote system: host/desktop system needs to have sshfs installed.
how to install sshfs: http://crazytoon.com/2008/10/07/sshfs-how-do-you-install-sshfs-and-fuse-centoslinuxredhat/
https://communities.intel.com/thread/56327?start=0&tstart=0

Most linux systems have this as part of their package management so to install it's a simple matter of calling the package manager such as apt-get or yum and installing the package.

apt-get install sshfs

On macs, it's also available in several of the package management systems, or, you can just download the packages from osxfuse, which might be simpler if you don't already have a package manager installed.

Once installed the packages work essentially the same in both Linux and OS X. The syntax is very similar to SCP:

sshfs <user@ip_address:path> <local_path>

If my Edison is configured as above and I want to mount the root home file system on Edison into a local directory called fsroot on my host machine, I would use the following commands.

daryl@host ~ $ mkdir fsroot
daryl@host ~ $ sshfs root@192.168.0.5:/home/root fsroot
That's it! The Edison files are now available in my home directory under fsroot. I can open them with an editor, write to them, save them, cross compile them, and they will be ready to execute on the Edison.

SSHFS is available for windows, although, the package as a very low version number and is currently on hiatus, so, I really can't report on how stable it is. However, I can report that it does work. There isn't a command line option, you have a gui which allows you to assign a drive letter to the remote system. Other than that, the operation is identical. When you install the package it will ask you to install several DLLs including one that is named Dokan. Don't be alarmed, Dokan is an open source package that provides similar user space file system functionality as FUSE, which is what the OS X and Linux packages are based on.



##Using another USB memory stick

If you have the arduino board then you can simply mount a USB thumb drive in the rightmost USB port on the Edison. Copy your files to the USB drive on your host machine and then eject as above. Now, with the small switch pointing to the standard USB port, plug in your thumb drive and execute the following commands. Note: I'm using the same flash directory as above.

root@edison:~#mkdir flash
root@edison:~#mount /dev/sda1 flash
This assumes that the first partition on your thumbdrive is the one that you want, and, that the drive is assigned to /dev/sda. For most people, this is probably the case. If you have other memory devices or multiple partitions this may not be true and you will need to reference the correct device. You can easily see which device your drive is assigned to by typing the dmesg command and looking for the references to your USB drive. The output should look something like this:

[ 3168.237191] scsi2 : usb-storage 1-1:1.0
[ 3169.232119] scsi 2:0:0:0: Direct-Access PNY  USB 2.0 FD   0.00 PQ: 0 ANSI: 4
[ 3169.234113] sd 2:0:0:0: Attached scsi generic sg0 type 0
[ 3169.235161] sd 2:0:0:0: [sda] 62529536 512-byte logical blocks: (32.0 GB/29.8 GiB)
[ 3169.236140] sd 2:0:0:0: [sda] Write Protect is off
[ 3169.236170] sd 2:0:0:0: [sda] Mode Sense: 23 00 00 00
[ 3169.237037] sd 2:0:0:0: [sda] Write cache: disabled, read cache: enabled, doesn't support DPO or FUA
[ 3169.247055] sda: sda1 sda2 < sda5 > sda3
[ 3169.270967] sd 2:0:0:0: [sda] Attached SCSI removable disk
This output tells me that my device is on /dev/sda and the second to last line tells me that I have four partitions. Most USB drives will probably only have a single partition, if you have more than one, just mount and unmount them in turn until you find the partition that has your files.

Don't forget to unmount the device before removing it from the Edison.

root@edison:~#umount flash