# Setting up the CharIoT Hub 

## Requirements

Hardware:
* Raspberry Pi (At least a Pi2 B model)
* Raspberry Pi power supply
* Ethernet cable
* 8GB SD Card
* RFM69 Pi Board - [Link](https://shop.openenergymonitor.com/rfm69pi-433mhz-raspberry-pi-base-station-receiver-board/) 

Software:
* Image for Latest lite version of Raspbian - this can be downloaded from [here](https://www.raspberrypi.org/downloads/raspbian/)
* EmonHub, available from [this github repo](https://github.com/emonhub/emonhub)
* NodeJS
* Python development tools


Procedure:
1. Burn the latest Raspbian lite image to the SD card

2. Enable SSH on the Pi (it is now disabled by default) and make the device secure (change default password and enable key authentication for SSH)
3. Update the OS with any security patches
4. Update the firmware of the RFM69 board using the instruction on [this wiki](https://wiki.openenergymonitor.org/index.php/RFM69Pi_V3)
5. Install NodeJS and Python Dev Tools
6. Install EmonHub software from above repo
