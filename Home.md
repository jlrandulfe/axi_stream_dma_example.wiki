# Project goal

This project includes an example of the usage of the AXI DMA interface for implementing the AXI-stream protocol. The goal was to assess the performance of this protocol, recording the timings for sending and getting back packets from the FPGA, using different frame lengths. Some algorithms were also tried over the data on both the FPGA and the processor, so a comparison between both could be made.

# Base materials

There are both a PS project and a PL project, developed using Vivado 2017.4 and its corresponding SDK.

The processor bare-bones project is built over the Xilinx provided example code _xaxidma_example_sg_intr.c_.

The tutorial in [this website](http://www.fpgadeveloper.com/2014/08/using-the-axi-dma-in-vivado.html) was followed for developing this project.
