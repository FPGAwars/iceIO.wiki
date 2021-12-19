![](https://github.com/FPGAwars/iceIO/raw/main/wiki/Logo/iceIO-collection-github.png)

# Contents

* [Youtube Videos](#youtube-videos)  
* [Introduction](#introduction)  
* [FPGA IO Blocks](#fpga-io-blocks)  
* [Installation in Icestudio](#installation-in-icestudio)  
  * [Quick Download](#quick-download)  
* [Using the collection](#using-the-collection)  
  * [InOut: Configuring a pin as input or oputput](#inout-configuring-a-pin-as-input-or-output)  
    * [Example 1: Using the InOut block (ICE40 FPGA)](#example-1-using-the-inout-block-ice40-fpga)  

# Youtube Videos

All the documentation is in English, except these videos which are in Spanish

**Click** on the images to see the **videos in Youtube** (TODO)

## Video 1: xxx

TODO

[![Click to see the youtube video (TODO)](http://img.youtube.com/vi//0.jpg)]()   

# Introduction

In this collection you will find **blocks** for working with the **FPGA pins**. Use it in your digital circuits for opensource FPGAs created with [icestudio](https://icestudio.io/). The blocks in this collection depend on a particular **FPGA family**. Each FPGA has its own Input/Output block. If you use the wrong block (a block that is for other FPGA) you will get an **error message**

These are **examples** of some blocks of this collection:

![](https://github.com/FPGAwars/iceIO/raw/main/wiki/images/intro-01.png)

Notice that these blocks have a **different color** than usual. This is for hightlighting the fact that they are **special blocks** that depends on the **type of FPGA**, and **should always** be connected to an **FPGA pin**

# FPGA IO Blocks

The FPGAs have some **special blocks** called PIOs (Programable Input/Outputs). These blocks are located near each of the **FPGA pins** and they are in charge of **configuring** each pin either as **input** or **output**. In addition, special features can be configured as well, like enabling the **internal pull-ups**

![](https://github.com/FPGAwars/iceIO/raw/main/wiki/images/iob-01.png)

Each **FPGA** has its own **specialized PIO blocks**. Usually these blocks are placed and configured **automatically** by the Synthesis tool. But sometimes it is needed to place them **manually** and connect their ports to our circuit. That is the case when using **bidirection** pins

The **iceIO collection** contains the blocks for **configuring** the **pins** and using them, for the different FPGA families

# Installation in Icestudio  

Find **information about collections** and **how to install** them on this link: [Installing the iceK collection in Icestudio](https://github.com/FPGAwars/iceK/wiki#installation-in-icestudio). It was written for the iceK collection as an example. Use the repo of the icewires collection instead

### Quick Download:
* Download the **ZIP file** from the [latest release](https://github.com/FPGAwars/iceIO/releases)
* ...or get the ZIP file with the **latest changes** from the main branch: [iceIO-main.zip](https://github.com/FPGAwars/iceIO/archive/refs/heads/main.zip)

# Using the collection

There are **two types** of blocks: one for **configuring the pins** as input or output, and other for enabling the **internal pull-ups**. All these blocks should always be conected directly to an FPGA pin (if not, you will get an error message). Also, these blocks only can be used for an FPGA family. They are not valid for all the FPGAs

## InOut: Configuring a pin as input or output

The **InOut** block is used for configuring the FPGA pin as input or output. It can be found in the **InOut Menu** and the **FPGA family** submenu (ex. InOut/ICE40/InOut)

![](https://github.com/FPGAwars/iceIO/raw/main/wiki/images/InOut-01.png)

This block has **4 ports**:

* **pin**: It should be conected directly to an FPGA pin. If it is connected to something different than a pin an error message is displayed
* **oe**: Output enable. This port is used for configuring the pin as input or output:
  **0**: The pin is configured as input
  **1**: The pin is configured as output
* **din**: Input data. When the pin is configured as input, the data comming from the outside can be read from this port
* **dout**: Output data. When the pin is configured as output, the bits written in this port are sent outside the FPGA 

### Example 1: Using the InOut Block (ICE40 FPGA)

This example is available on the **File/Examples/03-Split/Alhmabra-II** folder. The **two buttons** of the Alhambra-II board are shown on the **LEDs 7** and **0** respectivelly. This functionality can be implemented in different ways. In this examples a **2-bits Bus Split-all** block is used

![](https://github.com/FPGAwars/iceIO/raw/main/wiki/images/InOut-02.png)

The two buttons are read in a 2-bits Bus that is split into its two independent bits. The Most significant bit is shown on LED7 and the Less Significan Bit on the LED0 


TODO

# TODO

Work in progress

* Message errors:
  * Conect something different than a pin
  * Using the block with the wrong FPGA

-------
[![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Logos/fgpawars-banner.svg)](https://fpgawars.github.io/)