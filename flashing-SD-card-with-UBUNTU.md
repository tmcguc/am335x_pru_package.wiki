$ tar xJf ubuntu-13.04-console-armhf-2013-04-26.tar.xz

$ cd ubuntu-13.04-console-armhf-2013-04-26
Now probe your computer to find where the SD card is located (assuming you have plugged in the SD card already) and then run the command to start the setup_sdcard.sh script on the selected SD card (in my case /dev/sdc):

$ sudo ./setup_sdcard.sh --probe-mmc

$ sudo ./setup_sdcard.sh --mmc /dev/sdc --uboot bone_dtb


from: http://www.zachrohde.com/blog/2013/05/installing-ubuntu-on-the-beaglebone-black/