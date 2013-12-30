*some Important Notes
edma.c has good examples of how to set up the structs for param sets, although it does not appear to have an interface for linking param sets that point to each other.

spi-omap2-mcspi.c shows how spi transfers can be coordinated using interupts etc.and requesting Channels.   
Long and short of it we can use these examples, but what we need is much simpler so we need less code.  


## Seems pretty important   

arch/arm/boot/dts/am33xx.dtsi  sets up spi0 and spi1 with EDMA channels this conflicts with what we need to enable for our DMA. this is included in :   
linux-dev/KERNEL/arch/arm/boot/dts/am335x-boneblack.dts

seems like we will have to deal with this to get stuff working...   





### Addres memory mapping offsets  

TPCC (EDMA3CC) Address Block 0x4900_0000 to 0x490F_FFFF size 1MB   
TPTC0 (EDMATC0) 0x4980_0000 to 0x498F_FFFF   
TPTC1 0x4990_0000 to 0x499F_FFFF   
TPTC2 0x49A0_0000 to 0x49AF_FFFF   

### Event Registers (ER) offset 0x1000 this is a read only register
Event 17 SPIREVTO corresponds to McSPI0 CS0 Rx request it is a directly mapped event.  
This should be the only event we will need to enable.  


### DCHMAP17, (offset should be 0x144) for event 17   

> for event (20 offset is 0x150)

offset starts at 0x100 and increments by 4byte to end at 0x1fc for channel 63 so channel 17 is: 0x100 +0x44   

|PaRAM << 5| PaRAM set number for DMA channel goes from 0x0 to 0xFF (255) written to bits 13-5  
*You determine what the PaRAM set number is  make it go to PING sir  



### Shadow Regions DRAE0 etc.. not sure about these yet..   


## Event Enable Register
EER is read only (offset = 0x1020)  
To write to EER you have to set the bit in EESR event enable set register  

EESR Register (offset = 0x1030)  
Set bit  17 |1 << 17| (writing 0 has no effect)

EECR Register (offset = 0x1028)   
Clear bit 17 |1 << 17| (writing 0 has no effect, lets you change things without messing up other events good thinking TI...)   

### DMAQNUM0 to DMAQNUM7, not sure about these yet either


# Parameter RAM   
according to http://processors.wiki.ti.com/index.php/AM335x_EDMA_Driver%27s_Guide#Building_into_Kernel :  The system integrator should make sure that the DMA channels reserved to ARM side should also have the corresponding PaRAM Sets (at least) reserved to ARM side. Other PaRAM Sets available on the ARM side (lying between 64-255) could be used for link purpose.

USE DCHMAP to configure with parameter set number table 11-5 in TRM documents offsets for each register.   
Parameter set number 17 (offset = EDMAbase + 0x4220 to 0x423f) 
let's say we are using  64 PaRAM as well that would be(offset = EDMAbase + 0x4800 to 0x483f)

> test case event 20 that would be 20 (EDMAbase + 0x4280 to 0x429f)



### OPT channel options Parameter (byte offset = 0x0) , are you down with OPT??     
PRIV     |0 << 31| (set to user level, default)   
TCIENTEN |1 << 20| (Transfer interrupt is enabled, to send to CPU IER bit also must be set)   
TCC |TCC interrupt output << 12| this shows where transfer completion interrupt is mapped to the IPR register!  we will need to of these ping and pong!!!!     
FWID     |0x2 << 8| ( FIFO width is 32 bits, can possibly change this latter to work with A synchronized transfers 256 bits)  
STATIC   |0 << 3| (set is not static, default PaRAM is linked)    
SYNCDIM  |1 << 2| ( AB synchronized transfers each event triggers transfer of BCNT arrays of ACNT bytes)    
DAM      |0 << 1| (increment mode, default)    
SAM      |1 << 0| (constant addressing mode source is a FIFO)    


### EVENT 20 OPT channel options Parameter (byte offset = 0x0) , are you down with OPT??     
These are mostly the same as above

PRIV     |0 << 31| (set to user level, default)   
TCIENTEN |1 << 20| (Transfer interrupt is enabled, to send to CPU IER bit also must be set)   
TCC |TCC interrupt output << 12| this shows where transfer completion interrupt is mapped to the IPR register!  we will need to of these ping and pong!!!!       

> FWID    not needed    
> STATIC   |1 << 3| (set is static)    !!!!     

SYNCDIM  |1 << 2| ( AB synchronized transfers each event triggers transfer of BCNT arrays of ACNT bytes)  
    
DAM      |0 << 1| (increment mode, default)      

> SAM      |0 << 0| No constant addressing mode source is not a FIFO !!!!     


### Channel Source Address (byte offset = 0x4)   
SRC = 0x480301a0 ( McSPI0 CS0 DAFRX)   

>  For event 20 you define this!


### Count for 1st Dimension and 2nd (byte offset = 0x8)
Count for 1st Dimension: 
> ACNT = 4 (4 bytes in 32 bit word use this at first, test other values latter)   

Count for 2nd Dimension:  
> BCNT = 1 (Variable 1 to 8 for the number of ADC channels)  

Write these as 32 bit word  
> ACNT << 16 | BCNT


 
### Channel Destination Address ( byte offset = 0xc)
DST = set to PING or PONG BLOCK
 *you choose these starting block for PING and PONG

### BCNT index Source and Destination (byte offset = 0x10)   

Source BCNT Index:  
>SRCBIDX |0x0| (source BCNT index set to 0 constant addressing mode)  

Destination BCNT Index:
> DSTBIDX |0x4| (I think this is correct for every BCNt we increment 4 bytes size in offsets in a frame)

 Write these as 32 bit word :
> SRCBIDX << 16 | DSTBIDX

### LINK address and BCNT reload (byte offset = 0x14)  
LINK address
 *you set this PING or PONG PaRAM address
> No need to link for test case event 20

BCNTRLD |1|  ( only revelvant in A sychronzied transfer set to BCNT

Write to address together:
> LINK << 16| BCNTRLD

### Source and Destination C Count Index (byte offset = 0x18)

SRCCIDX should be 0 ( source is in constant address mode)

DSTCIDX ( should be ACNT x BCNT) for AB sync transfers

Write as 32 bit word:
>SRCCIDX << 16 | DSTCIDX


### C Count and Reserved block (byte offset = 0x1c)

CCNT  ( variable should be (samples_per_point) x (points_per_line)

RSVD = 0x0000 (always write 0 to here)
Write as 32 bit word:
>CCNT << 16 | RSVD
  

## IER Register (offset = 0x1050) Interrupt enable
Interrupt enable register cannot be used directly  
Use IESR and IECR to set and clear interrupts

All we need for our purposes is to make sure bit 17 is set and not screw up anything else....

### IESR Register(offset = 0x1060) 
To enable bit 17 in IER:  
IESR |1 << 17| (write a one into it)

### IECR Register(offset = 0x1058)  
writing a 1 will clear the bit in IER  
IECR |1 << 17|

## IPR Interrupt Pending register (offset =  0x1068)
if value in corresponding bit is 1 than the transfer has occurred for corresponding channel

Cannot be written to directly must be cleared from  ICR register

###ICR register (offset = 0x1070)
Write here to clear interrupt after CPU grabs data from ping or pong buffer



##Important notes about interrupts

Either the global or shadow regions for interrupts should be enabled but not both!!  
Transfer completion codes can be mapped to different IPR bits, we need this to have two interrupts for ping and pong buffers