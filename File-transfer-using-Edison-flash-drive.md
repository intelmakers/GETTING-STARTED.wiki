Step by step:

Copy the files on your host machine to the flash drive on the edison. I put them in a subdirectory to keep things neat but that's not strictly necessary.
Eject the flash storage from you desktop and then unplug the USB cable that is connected to the flash storage connector. If you are connecting with a USB terminal, then obviously you need to keep the other USB cable plugged in.
From your Edison console, you are going to mount the flash partition in some folder, the location doesn't matter, I created a folder called flash in the home directory.
Mount the flash partition mmcblk0p9 under the directory that you just created
Copy the files from the mounted directory to their final destination.
Unmount the flash partition.
Here are the commands for creating the directory and mounting the partition.

root@edison:~#mkdir flash
root@edison:~#mount -o offset=8192 /dev/mmcblk0p9 flash
Once you've moved the files then unmount the partition so that you don't run into problems when you reconnect your host machine.

root@edison:~#umount flash
It isn't necessary to delete the directory, but you might want to if you know that you won't use it again.