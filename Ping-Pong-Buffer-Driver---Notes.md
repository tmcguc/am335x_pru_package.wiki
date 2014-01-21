### Setting up BBB for EDMA3 Transfers

__Reminder: (Terrence: look at the SYSCONFIG and CCCFG register using devmem2)__

Basically the hardware (BBB) may not be configured for DMA transfers.

     13  * This EDMA3 programming framework exposes two basic kinds of resource:
     14  *
     15  *  Channel     Triggers transfers, usually from a hardware event but
     16  *              also manually or by "chaining" from DMA completions.
     17  *              Each channel is coupled to a Parameter RAM (PaRAM) slot.
     18  *
     19  *  Slot        Each PaRAM slot holds a DMA transfer descriptor (PaRAM
     20  *              "set"), source and destination addresses, a link to a
     21  *              next PaRAM slot (if any), options for the transfer, and
     22  *              instructions for updating those addresses.  There are
     23  *              more than twice as many slots as event channels.
     24  *
     25  * Each PaRAM set describes a sequence of transfers, either for one large
     26  * buffer or for several discontiguous smaller buffers.  An EDMA transfer
     27  * is driven only from a channel, which performs the transfers specified
     28  * in its PaRAM slot until there are no more transfers.  When that last
     29  * transfer completes, the "link" field may be used to reload the channel's
     30  * PaRAM slot with a new transfer descriptor.
     31  *
     32  * The EDMA Channel Controller (CC) maps requests from channels into physical
     33  * Transfer Controller (TC) requests when the channel triggers (by hardware
     34  * or software events, or by chaining).  The two physical DMA channels provided
     35  * by the TCs are thus shared by many logical channels.

### Learned So Far

Originally we set out to create a kernel driver that facilitated DMA transfers using the EDMA3 Channel Controller on the BBB. We quickly stumbled across the pre-packaged code "edma.c" - located in the Linux Kernel source dir: _/arch/arm/common/edma.c_ 

_edma.c_ contains core functions required for DMA transfers. These functions include raw READ/WRITE functions to the ARM architecture as well as those required to setup proper data structures and maintaining the correct order of operations as per instructions from the _TRM Section 11.5.3 "Setting up a Transfer"_

### Interface to edma.c

Terrence found that _"/KERNEL/sound/soc/davinci/davinci-pcm.c"_ is leveraging functions defined in _"edma.c"_ through the prototypes defined in _"platform_data/edma.h"_

From what I can tell they start with a structure in _"edma.h"_: 

     19 struct davinci_pcm_dma_params {
     20         int channel;                    /* sync dma channel ID */
     21         unsigned short acnt;
     22         dma_addr_t dma_addr;            /* device physical address for DMA */
     23         unsigned sram_size;
     24         struct gen_pool *sram_pool;     /* SRAM gen_pool for ping pong */
     25         enum dma_event_q asp_chan_q;    /* event queue number for ASP channel */
     26         enum dma_event_q ram_chan_q;    /* event queue number for RAM channel */
     27         unsigned char data_type;        /* xfer data type */
     28         unsigned char convert_mono_stereo;
     29         unsigned int fifo_level;
     30 };


and then inside _"davinci-pcm.c"_ another struct is defined: 


    struct davinci_runtime_data {
    	spinlock_t lock;
	int period;		/* current DMA period */
	int asp_channel;	/* Master DMA channel */
	int asp_link[2];	/* asp parameter link channel, ping/pong */
	struct davinci_pcm_dma_params *params;	/* DMA params */
	int ram_channel;
	int ram_link;
	int ram_link2;
	struct edmacc_param asp_params;
	struct edmacc_param ram_params;
    };

also defined in the __above struct__ is __edmacc_param__: 
this struct is defined in "/KERNEL/include/linux/platform_data/edma.h"


     44 /* PaRAM slots are laid out like this */
     45 struct edmacc_param {
     46         unsigned int opt;
     47         unsigned int src;
     48         unsigned int a_b_cnt;
     49         unsigned int dst;
     50         unsigned int src_dst_bidx;
     51         unsigned int link_bcntrld;
     52         unsigned int src_dst_cidx;
     53         unsigned int ccnt;
     54 };

__The above is stupid, not sure what noting those structs helps for posterity, but whatever__

The question I had when analyzing davinci-pcm.c and its contents are the purpose of _substream_ specifically _struct snd_pcm_substream *substream_ - it looks like this is fully defined in __pcm.h__ on Line 374.

@nikolasco says, "it's a [forward declaration](http://en.wikipedia.org/wiki/Forward_declaration) It resolves a circular dependency w/ _struct snd_pcm_ops_ and _struct snd_pcm_runtime_ Both depend on _substream all three are defined in sound/pcm.h but C generally requires names to be defined before use"

What this means is that C requires the struct to be declared before it is used/defined. This helps the compiler optimize for memory and such.

     static void davinci_pcm_enqueue_dma(struct snd_pcm_substream *substream)
     {
	     struct davinci_runtime_data *prtd = substream->runtime->private_data;
	     struct snd_pcm_runtime *runtime = substream->runtime;

__Notes for above:__ snd_pcm_substream is defind in pcm.h, this function requires an argument of a pointer to that struct. then our davinci_runtime_data *prtd is set equal to substream->runtime->private_data; and this means that substream has a field called runtime which is actually defined as snd_pcm_runtime (if you look in pcm.h) and private_data is defined as a field within the struct snd_pcm_runtime.

###Order of operations as per the TRM (11.5.3) of Setting up a Transfer

     Step 1. Initiate DMA Channel
      	a. Choose Type: DMA
  	b. Channel Mapping: Program DCHMAP with parameter set number to which the channel maps

In __edma.c__ line 313 map_dmach_param: This shows that edma.c takes care of channel mapping for us up to EDMA_MAX_DMACH which is set to 64. This routine takes the base offset and maps each channel (iterated) adding 32-bytes to the offset to correctly set the addresses for each channel.

***
      /**
      * map_dmach_param - Maps channel number to param entry number
      *
      * This maps the dma channel number to param entry numberter. In
      * other words using the DMA channel mapping registers a param entry
      * can be mapped to any channel
      *
      * Callers are responsible for ensuring the channel mapping logic is
      * included in that particular EDMA variant (Eg : dm646x)
      *
      */
     static void __init map_dmach_param(unsigned ctlr) {
	     int i;
             for (i = 0; i < EDMA_MAX_DMACH; i++)
                  edma_write_array(ctlr, EDMA_DCHMAP , i , (i << 5));
     }  
***

  	c. Shadow Region: N/A
  	d. Triggering: Manual (Test) External (Prod)
 	e. Queue: Setup DMAQNUM to map the event to the respective event queue
      Step 2. Parameter Set Setup
  	a. Program the PaRAM set number associated with the channel
  		Ping/Pong Buffering PaRAM Setup
  		Instead of one parameter set, there are two; one for transferring data to/from the ping buffers and one for transferring data to/from the pong buffers.
 		Note: https://github.com/tmcguc/am335x_pru_package/wiki/EDMA3cc-configuration
      Step 3. Interrupt Setup
 	a. Enable the interrupt in the IER/IERH by writing into IESR/IESRH
 	b. Ensure that EDMA3CC completion interrupt (global) is enabled properly in the device interrupt controller
 	d. Setup the interrupt controller properly to receive the expected EDMA3 interrupt
      Step 4. Initiate Transfer
        a. Event Trigger Source
  	 i. External
  	 iii. Manually triggered transfers will be initiated by writes to the Event Set Registers (ESR/ESRH)
      Step 5. Wait for Completion
 	a. Interrupts Enabled: EDMA3CC will generate a completion interrupt to the CPU whenever transfer completion results in setting the corresponding bits in the interrupt pending register (IPR/IPRH)
 		The set bits must be cleared in the (IPR/IPRH) by writing to corresponding bit in (ICR/ICRH)
 

