# ECE520_Design_Project_Part_2

## Overview
Part 2 of the Design Project builds a complete hardware/software system built around the verified SPI master module from part 1 of the Design Project. The SPI Master module will be integrated into a custom AXI_lite peripheral IP. The IP will be packaged in Vivado and connected to the Zynq Processing System using an AXI interconnect. The SPI signals will be routed through the FPGA to the Digilent PMOD ALS. A Vitis C application will configure the controller and reat the ambient light data from the PMOD ALS. 

## Design Summary 
I added the verfied SPI master files from part 1 into a new Vivado project. I added the required ports to the module and declared the internal signals inside the spi_controller_v1_0_S00_Axi.v to connect the AXI registers to the SPI master.

## Known Issues or Limitations
I ran into some issues when packaging the custom AXI_lite SPI controller IP in Vivado. Although I declared the SPI signals in the file, Vivado did not expose them as ports in the packaged IP. 

<img width="916" height="372" alt="image" src="https://github.com/user-attachments/assets/154a3931-4e4f-4ee2-9ef7-28bc5f7b7419" />
