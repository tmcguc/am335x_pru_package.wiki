### Learned So Far

Originally we set out to create a kernel driver that facilitated DMA transfers using the EDMA3 Channel Controller on the BBB. We quickly stumbled across the pre-packaged code "edma.c" - located in the Linux Kernel source dir: _/arch/arm/common/edma.c_ 

_edma.c_ contains core functions required for DMA transfers. These functions include raw READ/WRITE functions to the ARM architecture as well as those required to setup proper data structures and maintaining the correct order of operations as per instructions from the _TRM Section 11.5.3 "Setting up a Transfer"_

### interface to edma.c

Terrence found that _"/KERNEL/sound/soc/davinci/davinci-pcm.c"_ is leveraging functions defined in _"edma.c"_ through the prototypes defined in _"platform_data/edma.h"_

From what I can tell they start with the main structure in _"edma.h"_: 
`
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
`

and then inside _"davinci-pcm.c"_ it is defined inside the main struct for this code: 

`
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
`


