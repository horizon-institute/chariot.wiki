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
2. [Login to the emonpi](https://community.openenergymonitor.org/t/login-into-emonpi/899).
3. Enable SSH on the Pi (it is now disabled by default) and make the device secure (change default password and enable key authentication for SSH), type

      $ sudo raspi-config 

Navigate to 'advanced settings' to enable SSH. 

4. Update the OS with any security patches

      `$ sudo apt-get update`

`      $ sudo apt-get upgrade`

4. Update the firmware of the RFM69 board using the instruction on [this wiki](https://wiki.openenergymonitor.org/index.php/RFM69Pi_V3)
5. Install NodeJS and Python Dev Tools
6. Install EmonHub software from above repo
7. Replace src files and settings file for emon hub with ones from the hub directory in this repo
8. Verify that the service file for emon hub is present, if it isn't then make one (an example for init.d is in this repo)
9. Clone the local-web-service files onto your pi, npm install the packages needed and add a start up service for the node app
10. Register your pi on the installed chariot server using the mac address for interface eth0
11. Verify that the dip switches on the emonTH sensors you wish to use are set according [this page](https://openenergymonitor.org/emon/modules/emonTH) - node ID 23 is for the external sensor
