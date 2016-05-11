Windows:
- Connect Edison's OTG  uUSB port to your PC with uUSB-USB cable. You should see drive D: appearing at your FileExplorer 
- Copy the files on your host machine to the flash drive on the edison. I put them in a subdirectory to keep things neat but that's not strictly necessary.
- Eject the flash storage from you desktop and then unplug the USB cable that is connected to the flash storage connector. If you are connecting with a USB terminal, then obviously you need to keep the other USB cable plugged in.
- From your Edison console, mount the flash partition in some folder (for example 'flash')

``root@edison:~#mkdir flash``
``root@edison:~#mount -o offset=8192 /dev/mmcblk0p9 flash``

- Copy the files from the mounted directory to their final destination.
``root@edison:~#cp -rf ./flash ~``

- Unmount the flash partition and remove temporary folder

``root@edison:~#umount flash``
``root@edison:~#rm flash -rf``
