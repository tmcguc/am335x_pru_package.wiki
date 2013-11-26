It looks like you can only flash specially-crafted images to the eMMC: 
This was tested by Andrew Righter using Ubuntu 13.04 on a Beagle Bone Black.

STEPS: 
Download eMMC crafted image of Ubuntu 13.04: 
http://rcn-ee.net/deb/flasher/raring/BBB-eMMC-flasher-ubuntu-13.04-2013-10-08.img.xz

Follow directions in [1]:
- Copy the Ubuntu 13.04 Compressed Image File (img.xz) to a MicroSD card
 - We used the command: xz -cdvv ./BBB-eMMC-flasher-ubuntu-13.04-2013-10-08.img.xz > /dev/sde
- After you have put the BeageBone Black Ubuntu Flasher image on a micro SD card, insert it into the powered-off BBB. **Note: Also make sure you have a keyboard, mouse, display, and Ethernet connected**

While holding down the 'boot' button, apply power to the board. Continue to hold the 'boot' button until the USER LEDs begin to flash

    You should use a 5V external power source, USB power may not work

After about a minute your screen should show the login prompt.
Leave the board be for about 10 minutes; the image is being flashed to the eMMC
After about 10 minutes have passed the 4 LEDs should be solid and not flickering. Remove the power, remove the mirco SD, and then re-apply power to the board
It will take a minute or two for the board to boot to the log-in screen

    User is: ubuntu
    Password is: temppwd

    Note: echo is turned off for typing in password

You should now be in the command terminal for Ubuntu and your BeagleBone Black will boot here from now on.
References:

[0] - http://learn.adafruit.com/beaglebone-black-installing-operating-systems/ubuntu

[1] - http://elinux.org/Beagleboard:Ubuntu_On_BeagleBone_Black

[2] - http://elinux.org/BeagleBoardDebian#eMMC:_BeagleBone_Black


