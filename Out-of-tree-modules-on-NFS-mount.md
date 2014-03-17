Running this command tells makre were the linux file sysyem is then builds the modules in the current directory

`/OutTree $ make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- -C /home/mightydev/linux-dev/KERNEL/ SUBDIRS=$PWD modules`