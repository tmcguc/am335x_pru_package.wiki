This is a very ugly, hack-y way to force the Beagle Bone Black to boot to the MicroSD card every time without holding down the BOOT BUTTON (button right above SD card) 

- From your current file system:
`
cd /boot/uboot      (change directory to /boot/uboot) then
mv ./MLO ./MLO.old  (rename it to something the loader won't understand)
`

**I moved the MLO file into my home directory the first test but then realized if you reboot to test it, the Beagle Bone Black will not see the MLO file and boot to SD card every time instead of the eMMC. So, renaming is probably more ideal.**

If you moved the MLO file and can not access it after rebooting your Beagle Bone Black:
THERE IS HOPE! 
You can just boot from the SD card and mount:
`
mount /dev/mmcblk1p1 /uboot/boot
mount /dev/mmcblk1p2 /media/<any-dir-name
`

You can recover the MLO file from the file system mounted in /media/<any-dir-name> and place it back into the /uboot/boot/ directory. This will allow the Beagle Bone Black to boot back into the eMMC by default.
