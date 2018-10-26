Here is included a detailed description of the components and code in the project.

# Programmable software (PS) design 

The software programmed on the PS is formed by one main script, which can be read [here](https://github.com/jlrandulfe/axi_stream_dma_example/blob/master/axi_stream_dma.sdk/axi_dma_interrupt/src/xaxidma_example_sg_intr.c). The main operations of this script are the following:

* The AXI DMA is initialized, using the variable type _XAxiDma_, and the transmission and reception memory blocks are specified and set as uncacheable.
* The interruption from the PL is configured as well, so the program is acknowledged when the writing or reading are finished.
* Data of previously defined length is created. The packet length is 256 units, and the number of packets and Buffer Descriptors (BDs) per packet are specified as well in the code. A arbitrary pattern is used for creating the data.
* The data is sent to the DMA engine. First of all, the buffer is flushed. Then, the pointer to the beginning of the data is specified to the DMA buffer, and it is increased until the whole length of the data is covered. Finally, the program indicates the DMA that it can start the transaction.
* The processor becomes idle at this moment. A void while loop is started, until the transmission and reception of the data is sent.
* Finally, a function for checking the received data is run. The data is printed to the screen, so the user can do a manual inspection of it.


Moreover, the _xtime_l.h_ library was included in the project, so variables of the timer type _XTime_ could be defined in order to measure the timing of the different sections of the code. The timers count the total amount of clock cycles. Hence, the values are divided by _COUNTS_PER_SECOND_ in order to get the time value (Afterwards is multiplied by 10^6, so the value is printed in microseconds)




# Programmable logic (PL) design 

The logic developed on the PL part of the Zynq contains the following components:

* An AXI DMA component. It is configured from the processor through an AXI-Lite bus, and then it bursts data to the FPGA using the AXI-Strem protocol, through the HP0 port (The GP ports don't support the stream protocol). The next image, obtained from [this tutorial](http://www.fpgadeveloper.com/2014/08/using-the-axi-dma-in-vivado.html), shows the interconnection between the processor, DMA, and FPGA.

![DMA connection](http://www.fpgadeveloper.com/wp-content/uploads/2014/08/fpga_developer_20140806_130447.png)

* An AXI-Stream data FIFO is interconnected with the DMA, being the FIFO the slave and the DMA the master of this communication.
* A custom IP block is connected to the aforementioned FIFO. In this block, a custom algorithm is applied to the incoming data, and the result is sent through a master AXI-Stream port. The code of the algorithm can be obtained [here](https://github.com/jlrandulfe/axi_stream_dma_example/blob/master/ip_repo/stream_algorithm.vhd), and the whole design of the IP is stored [here](https://github.com/jlrandulfe/axi_stream_dma_example/tree/master/ip_repo/stream_processing_1.0). It basically consists on a simple adder, that will set in the output the double of the input value. Its operation is hence atomic, and does not introduce any delay in the pipeline. The implemented hardware is shown in the next figure.

![custom IP](https://github.com/jlrandulfe/axi_stream_dma_example/blob/master/resources/custom_ip_schematic.png)
* A second AXI-Stream data FIFO, connected through its slave port to the custom IP, and its master port to the DMA through the AXI interconnect.
* A concat component for wiring the interruptions of end of writing and end of reading to the Zynq7 processor.

![Block design of the PL](https://github.com/jlrandulfe/axi_stream_dma_example/blob/master/resources/custom_ip_design.png)

