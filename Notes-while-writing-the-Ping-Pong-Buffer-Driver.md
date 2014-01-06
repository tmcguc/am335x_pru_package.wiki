### Learned So Far

Originally we set out to create a kernel driver that facilitated DMA transfers using the EDMA3 Channel Controller on the BBB. We quickly stumbled across the pre-packaged code "edma.c" - located in the Linux Kernel source dir: _/arch/arm/common/edma.c_ 

_edma.c_ contains core functions required for DMA transfers. These functions include raw READ/WRITE functions to the ARM architecture as well as those required to setup proper data structures and maintaining the correct order of operations as per instructions from the _TRM Section 11.5.3 "Setting up a Transfer"_

 