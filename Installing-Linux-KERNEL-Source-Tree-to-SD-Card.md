## Overview

While developing on the Beaglebone Black I decided to go with installing the OS (Ubuntu) onto the MMC Flash memory, which on the A5A model is about 2GB. My rootfs is using about 1.7GB while my Boot partition is only about 70MB. Because we want to develop Linux Kernel Drivers for the Beaglebone Black (ARM) platform, we need a series of Header (.h) files, that exist within the Linux Kernel Source tree. The Linux Source tree, downloaded directly from Linus' GitHub repository is about 700-800MB during install and reduces down to about 572MB. This meant that I needed some more space, outside of Flash Memory. 

## Let's Begin
*tl;dr - Installed OS to Flash Memory. Flash is only 2GB, *UH OH*! Needed more space to load Linux Kernel Source tree to dev. kernel drivers, extending using MicroSD card formatted as EXT4 filesystem. *YAY*!

MicroSD cards to the RESCUE! 

For some reason I am currently under the assumption that a 4GB uSD (I use u for micro, because I think I'm cool) card is the largest you can use on the 32-bit ARM Beaglebone platform - this may be wrong and I don't feel like chasing down a reference, but this is what I know works ATM.

### Step 1: Format MicroSD

I highly recommend using *gparted* on a Linux system. This tool has saved my ass dozens of times when *fdisk* is a little too scary. 

Pop in your uSD card.

> dmesg | tail

You should see a *device name* pop up, something like: */dev/sdb* - this is required so that we format the correct disk, otherwise you can **seriously fuck shit up**

Open *gparted* and on the drop-down, on the right-hand side choose the correct disk, */dev/sdb* or whatever it happens to be on your system. **Use some common sense here, if this is a new MicroSD card, there's probably not a lot of used space here.**

Format the disk as EXT4 (tested) and Apply the Changes, Exit when complete.

### Step 2: Mount the disk

After you have formatted your MicroSD card, pop it out and back in again. 

> dmesg | tail

to see what the loaded disk is named now. You'll have to make a directory where you want to mount the new disk to, I chose */media/microsd* - you'll need the new name of your formatted uSD partition, below mine is */dev/mmcblk0p1* - note: this is a partition and not the disk itself.

> mkdir -p /media/microsd

[optional step to understand what the -p flag means]

> man mkdir

> sudo mount /dev/mmcblk0p1 /media/microsd

Execute: 
> df -h

to see:

> /dev/mmcblk0p1  3.6G  572M  2.8G  17% /media/microsd

and execute: 

> dmesg | tail

to see:

> [  165.364295] EXT4-fs (mmcblk0p1): mounted filesystem with ordered data mode. Opts: (null)

### Step 3: Sacrafice a small farm animal to Robert C Nelson

Now that you have an extended filesystem mounted at */media/microsd* or wherever your silly ass decided to make a new directory. We need to download my personal modification to Robert C Nelson's super simple useful script to install the linux kernel source tree to our Beaglebone Black.

Script: 
> cd /media/microsd

> curl -O https://github.com/theqlabs/am335x_edma/blob/master/bb-get-rcn-kernel-source-install-to-sd.sh

> chmod +x ./bb-get-rcn-kernel-source-install-to-sd.sh

> ./bb-get-rcn-kernel-source-install-to-sd.sh

**Note: If you used the same directory as I did */media/microsd* you shouldn't have to change anything. If you used a different directory to mount the MicroSD card then find all instances of /media/microsd in the above script and replace it with your directory name.**

This script should run without error. 

### Step 3: Symlink

Finally, you have to link the Linux Kernel directory to your rootfs so: 

> cd /media/microsd/usr/src

> sudo ln -s ./linux-`uname -r` /usr/src/`uname -r`

*Note: uname -r prints the kernel version you're running. when you download the linux kernel source tree or headers, you need to verify you download the correct one for your kernel. the script should do this automatically. For example: my kernel is: *linux-3.8.13-bone28**

### Step 4: Build all the damn kernel drivers you want

**Do a sexy dance**

[Thank Robert C Nelson](mailto:robertcnelson@gmail.com)

