So in the 3.8 kernel being used on the Beagle Bone Black (BBB), the ridiculous board files have been removed thanks to a rant by Linus, ARM developers started to support the idea of Device Tree Data Structures. Device Trees are simply files that contain information for the kernel about how to configure the device (which components to enable, GPIO settings, input/output directions, etc.) It seems that the Device Tree support happened during the jump from 3.2 to 3.8 kernel. During this jump you would edit DTS (text-based) files with the configuration of your choice, compile these DTS files into DTB files and load them on a hardware reboot. 

Luckily we get to stand on the shoulders of many amazing developers and utilize what are called Device Tree Overlay files, DTBO ... created in the exact same way: Writing DTS files and compiling them using DTC but with the -@ flag, to ensure the system knows it's an Overlay file and not a normal DTB file.

**Note: the -@ flag was not supported natively with DTC so a [patch](https://github.com/beagleboard/meta-beagleboard/blob/96bb2c4ca95cba3b78615c4363c65fcd65cb188a/common-bsp/recipes-kernel/dtc/dtc/0001-dtc-Dynamic-symbols-fixup-support.patch) exists online to add support and then you just need to recompile DTC on the BBB to compile overlay (dtbo) files correctly.** 

**What is the difference between DTB and DTBO you ask?**

An DTBO, or Overlay file, is one that can be loaded directly into a running kernel rather than on reboot of the device. A handy trick for complete usability and an obvious disdain for doing kernel development and recompiling (YUCK!)

These files have the format: ${PART_NUMBER}-${REV}.dt* - In our example below BB-PRU is the part number and 00A0 is the revision.

For reference some DTC commands on how to compile and load DTBO files: 
`dtc -O dtb -o BB-PRU-00A0.dtbo -b 0 -@ BB-PRU-00A0.dts`

Then: 
`cp BB-PRU-00A0.dtbo /lib/firmware/`

Load:
`echo BB-PRU:00A0 > /sys/devices/bone_capemgr.9/slots`

Verify FW Loaded:
`cat /sys/devices/bone_capemgr.9/slots`

> 0: 54:PF--- 

> 1: 55:PF--- 

> 2: 56:PF--- 

> 3: 57:PF--- 

> 4: ff:P-O-L Bone-LT-eMMC-2G,00A0,Texas Instrument,BB-BONE-EMMC-2G

> 5: ff:P-O-L Bone-Black-HDMI,00A0,Texas Instrument,BB-BONELT-HDMI

> 6: ff:P-O-L Override Board Name,00A0,Override Manuf,BB-PRU

To get rid of pin conflicts disable HDMI modify /boot/uboot/uEnv.txt add this line:
optargs=capemgr.disable_partno=BB-BONELT-HDMI



To Remove Loaded Firmware (6):
`echo -6 > /sys/devices/bone_capemgr.9/slots`

Verify Pins:
`cat /sys/kernel/debug/gpio`

Reference:
1. [Hipster Circuits - PRU](www.hipstercircuits.com/category/pru)
2. [Beaglebone and the 3.8 Kernel](https://docs.google.com/document/d/17P54kZkZO_-JtTjrFuVz-Cp_RMMg7GB_8W9JK9sLKfA/edit?hl=en&forcehl=1&pli=1#)

echo BB-SPI0-01:00A0 > /sys/devices/bone_capemgr.9/slots

Pinmux info is in these files:
/sys/kernel/debug/pinctrl/44e10800.pinmux/pins






[  457.222125] bone-capemgr bone_capemgr.9: slot #7: generic override     
[  457.222176] bone-capemgr bone_capemgr.9: bone: Using override eeprom data at slot 7       
[  457.222230] bone-capemgr bone_capemgr.9: slot #7: 'Override Board Name,00A0,Override Manuf,BB-SPI0-01'     
[  457.222496] bone-capemgr bone_capemgr.9: slot #7: Requesting part number/version based 'BB-SPI0-01-00A0.dtbo     
[  457.222552] bone-capemgr bone_capemgr.9: slot #7: Requesting firmware 'BB-SPI0-01-00A0.dtbo' for board-name 'Override Board Name', version '00A0'      
[  457.237156] bone-capemgr bone_capemgr.9: slot #7: dtbo 'BB-SPI0-01-00A0.dtbo' loaded; converting to live tree     
[  457.237622] bone-capemgr bone_capemgr.9: slot #7: #2 overlays    
[  457.317091] edma-dma-engine edma-dma-engine.0: allocated channel for 0:17    
[  457.317269] edma-dma-engine edma-dma-engine.0: allocated channel for 0:16    
[  457.325302] bone-capemgr bone_capemgr.9: slot #7: Applied #2 overlays.    
  
  
root@arm:/home/ubuntu# echo BB-SPI1-01:00A0 > /sys/devices/bone_capemgr.9/slots
root@arm:/home/ubuntu# dmesg |tail    
[  807.631824] bone-capemgr bone_capemgr.9: slot #8: Requesting firmware 'BB-SPI1-01-00A0.dtbo' for board-name 'Override Board Name', version '00A0'    
[  807.635578] bone-capemgr bone_capemgr.9: slot #8: dtbo 'BB-SPI1-01-00A0.dtbo' loaded; converting to live tree    
[  807.637121] bone-capemgr bone_capemgr.9: slot #8: #2 overlays   
[  807.647934] of_get_named_gpio_flags exited with status 113   
[  807.647992] of_get_named_gpio_flags exited with status 7   
[  807.709979] edma-dma-engine edma-dma-engine.0: allocated channel for 0:45   
[  807.710173] edma-dma-engine edma-dma-engine.0: allocated channel for 0:44   
[  807.815248] edma-dma-engine edma-dma-engine.0: allocated channel for 0:43   
[  807.815430] edma-dma-engine edma-dma-engine.0: allocated channel for 0:42   
[  807.825296] bone-capemgr bone_capemgr.9: slot #8: Applied #2 overlays.   

root@arm:/home/ubuntu# echo BB-PRU:00A0 > /sys/devices/bone_capemgr.9/slots   
root@arm:/home/ubuntu# dmesg |tail    
[ 1065.502360] bone-capemgr bone_capemgr.9: slot #9: generic override   
[ 1065.502416] bone-capemgr bone_capemgr.9: bone: Using override eeprom data at slot 9    
[ 1065.502469] bone-capemgr bone_capemgr.9: slot #9: 'Override Board Name,00A0,Override Manuf,BB-PRU'   
[ 1065.510481] bone-capemgr bone_capemgr.9: slot #9: Requesting part number/version based 'BB-PRU-00A0.dtbo   
[ 1065.510553] bone-capemgr bone_capemgr.9: slot #9: Requesting firmware 'BB-PRU-00A0.dtbo' for board-name 'Override Board Name', version '00A0'   
[ 1065.513095] bone-capemgr bone_capemgr.9: slot #9: dtbo 'BB-PRU-00A0.dtbo' loaded; converting to live tree
[ 1065.513618] bone-capemgr bone_capemgr.9: slot #9: #1 overlays   
[ 1065.531731] omap_hwmod: pruss: failed to hardreset   
[ 1065.555906] bone-capemgr bone_capemgr.9: slot #9: Applied #1 overlays.   
[ 1065.630271] pruss_uio 4a300000.pruss: pins are not configured from the driver   

## Starting up our DT overlay

`dtc -O dtb -o BB-BONE-MIGHTY-00A1.dtbo -b 0 -@ BB-BONE-MIGHTY-00A1.dts`

echo BB-BONE-MIGHTY:00A1 > /sys/devices/bone_capemgr.9/slots



vim /etc/rc.local
add 
echo BB-BONE-MIGHTY:00A1 > /sys/devices/bone_capemgr.9/slots