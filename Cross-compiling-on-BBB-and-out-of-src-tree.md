### Out of tree

Running this command tells make were the linux file system is then builds the modules in the current directory

`/OutTree $ make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- -C /home/mightydev/linux-dev/KERNEL/ SUBDIRS=$PWD modules`

Copy into rootfs:
`sudo cp hello2.ko  /home/mightydev/BBB/rootfs/lib/modules/3.8.13-bone41/kernel/drivers/char/examples/`
  


Logged into embedded beaglebone go to file location and run:
`sudo insmod hello2.ko`

`lsmod`

`sudo rmmod hello2.ko`

Type in 

`dmesg|tail`

And you should see the module init and exit messages:

`[747023.661435] Hello Example OUTTREE Init `

`[747098.635380]  Hello Example Exit`


### Compiling inside of rootfs

Need to modify the make files so it knows where the headers are the headers are in the expected place but they are linked on the NFS server side. While logged into BBB you can't compile but we can cross compile fine:

`make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- -C /home/mightydev/BBB/rootfs/lib/modules/3.8.13-bone41/build M=$(PWD) modules`

same goes for clean
