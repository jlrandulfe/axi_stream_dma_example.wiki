Before running the experiments, the project was tested using the _CheckData()_ function in the C program. It was tested for a series of 256 values, and the values were printed as well for manual inspection. In the following figure is shown the initial obtained values, using Putty to connect to the board.

![check results](https://github.com/jlrandulfe/axi_stream_dma_example/blob/master/resources/adder_response.png)

After this test, it could be asserted that the FPGA and the microprocessor were working correctly.


# Experiment 1: PS-PL streaming timing diagram

The first experiment that was performed in this project was the measurement of the different time intervals throughout the application for sending data to the PL from the PS and bouncing it back, using the AXI DMA and AXI-Stream

The number of packets and BDs per packet were varied, in order to assess the influence of this values over the processing and communication timing. The data of the stream is divided into the following fields:

* Number of packets
* Number of BDs per packet
* Maximum packet length

Hence, the total amount of sent bytes is multiplication of the previous 3 values. In the following table is shown the timing for ordering the DMA to send the specified data (time after which the processor becomes iddle), and the total communication time (until the receive interrupt is raised).

|      | 256 Bytes |  1280 B  |  2560 B |  7680 B |  12800 B |  25600 B |
|:----:|:---------:|:--------:|:-------:|:-------:|:--------:|:--------:|
| SEND |  3.25 us  |  8.18 us | 14.3 us | 37.8 us | 61.86 us | 121.3 us |
| WAIT |   8.5 us  | 16.07 us | 25.2 us | 62.4 us |  98.8 us |  190 us  |


The previous results were converted to Byte rate, dividing the total amount of bytes by the time the process took. The following table depicts these results.

|      | 256 Bytes |  1280 B  |  2560 B |  7680 B |  12800 B |  25600 B |
|:----:|:---------:|:--------:|:-------:|:-------:|:--------:|:--------:|
| SEND |  78.8 MB/s  |  156.5 MB/s | 179.3 MB/s | 202.6 MB/s | 206.8 MB/s | 211 MB/s |
| WAIT |   30.1 MB/s  | 79.7 MB/s | 101.6 MB/s | 123.1 MB/s |  129.6 MB/s |  134.7 MB/s  |


In the following graph is plotted the trend of the communication byte rates for the different packets lengths

![baud trend](https://github.com/jlrandulfe/axi_stream_dma_example/blob/master/resources/byte_trend.png)


For the writing process, it was analyzed also what was the time employed for. In the following 2 charts are showed the distribution of sending packets time for a data frame of 256 bytes and for 25600 bytes.

![sending_256](https://github.com/jlrandulfe/axi_stream_dma_example/blob/master/resources/sending_256.png)

![sending_25600](https://github.com/jlrandulfe/axi_stream_dma_example/blob/master/resources/sending_25600.png)


# Experiment 2: vector element-wise operation on the data

In this experiment is compared the performance of an element-wise operation on a vector when it is performed on the processor, versus the time it takes performing it on the FPGA. The timing results are showed in the next table.

Namely, the implemented algorithm was a vector adder, where the each element of the output vector is the corresponding value of the input vector multiplied by 2 (or added by itself).

It was done the test on a vector of 2560 elements (bytes), and it was compared the processor time for implementing the algorithm in the processor itself, against the the time for sending using the explained streaming architecture and processing it in the FPGA. The final timing results for both devices are the following:

* Operation done in the microprocessor: **121 microseconds**
* Operation done in the FPGA: **25.2 microseconds**

It is noticeable that the FPGA itself do not add any additional time than the needed for the data to be streamed there and back, as the addition is an atomic operation that can be performed in less time than the needed for a new value to be presented in the IP input.


# FPGA usage reports

The usage and power consumption of the FPGA was checked as well, using the Vivado tools. In the following images are shown the floor planning of the FPGA, and the power resources used by the board, respectively.

![floor planning](https://github.com/jlrandulfe/axi_stream_dma_example/blob/master/resources/floorplanning.png)


![power](https://github.com/jlrandulfe/axi_stream_dma_example/blob/master/resources/power_consumption.png)




