Welcome to the wiki wiki!

DL debian net inst iso.
Main USB stick == /dev/sdb ==> Don't mount it.
Firmware USB stick == /dev/sdc ==> Format it in FAT32

For the main stick : cat debian.iso > /dev/sdb && sync
For the firmware : 
- find the firmwares you want and copy them on the USB stick.
- unpack the deb files : `dpkg-deb --extract firmware-realtek_0.43_all.deb .`
- You should find a lib and an usr folder.
- trash the usr folder and in the lib one get everything under the firmware subfolder and copy it in the USB's root.
- clean the rest.
- umount the USB.

During the installation of Debian : 
- When asked for the firmwares : Ctrl + Alt + F2.
- Stick the USB in.
- dmesg to get the /dev/sdX.
- mkdir /lib/firmware
- mount /dev/sdX /lib/firmware
- Ctrl + Alt + F5 ==> Back to the installation GUI.
- Search for them and it should find them now !
