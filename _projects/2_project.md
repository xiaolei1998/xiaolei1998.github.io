---
layout: page
title: RISC-V on FPGA
description: An open-source processor running C programs on a Xilinx FPGA.
img: assets/img/HBSoC/evb.png
importance: 2
category: work
---

I ported a RISC-V soft core to a Xilinx development board. To connect the processor to memory and peripherals, I configured the buses, synchronised clocks and integrated Xilinx DMA, AXI GPIO and AXI BRAM components.

{% include figure.liquid path="assets/img/HBSoC/hbsoc.png" alt="Schematic of the RISC-V system on the FPGA" class="img-fluid" %}

I used an oscilloscope, a multimeter and JTAG debugging to check the hardware and verify that the processor could run C programs.
