This project includes an example of the usage of the AXI DMA interface for implementing the AXI-stream protocol. It is formed by both a PS project and a PL project, developed using Vivado 2017.4 and its corresponding SDK.

The processor bare-bones project is built over the Xilinx provided example code _xaxidma_example_sg_intr.c_.

The tutorial in [this website](http://www.fpgadeveloper.com/2014/08/using-the-axi-dma-in-vivado.html) was followed for setting up the initial project skeleton.

# Programmable software (PS) design 

The software programmed on the PS part of the Zynq does the following:

* The AXI DMA is initialized, and the transmission and reception memory blocks are specified and set as uncacheable.
* The interruption from the PL is configured as well, so the program is acknowledged when the writing or reading are finished.
* Data of previously defined length is created. The packet length is 256 units, and the number of packets and Buffer Descriptors (BDs) per packet are specified as well in the code. A arbitrary pattern is used for creating the data.
* The data is sent to the DMA engine. First of all, the buffer is flushed. Then, the pointer to the beginning of the data is specified to the DMA buffer, and it is increased until the whole length of the data is covered. Finally, the program indicates the DMA that it can start the transaction.
* The processor becomes idle at this moment. A void while loop is started, until the transmission and reception of the data is sent.
* Finally, a function for checking the received data is run. The data is printed to the screen, so the user can do a manual inspection of it.

# Programmable logic (PL) design 

The logic developed on the PL part of the Zynq contains the following components:

* An AXI-Stream data FIFO is interconnected with the DMA, being the FIFO the slave and the DMA the master of this communication.
* A custom IP block is connected to the aforementioned FIFO. In this block, a custom algorithm is applied to the incoming data, and the result is sent through a master AXI-Stream port.
* A second AXI-Stream data FIFO, connected through its slave port to the custom IP, and its master port to the DMA through the AXI interconnect.
* A concat component for wiring the interruptions of end of writing and end of reading to the Zynq7 processor.


