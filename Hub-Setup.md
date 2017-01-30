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


## Procedure

### Prepare the Pi

* Burn the latest [Raspbian lite image](https://www.raspberrypi.org/downloads/raspbian/) to the SD card and boot up the RPi with the sd card inserted.
* [Login to the RPi](https://www.raspberrypi.org/forums/viewtopic.php?&t=20616).
<!--* [Login to the emonpi](https://community.openenergymonitor.org/t/login-into-emonpi/899).-->
* Enable SSH on the Pi (it is now disabled by default) and make the device secure (change default password and enable key authentication for SSH).

     `$ sudo raspi-config`

Navigate to 'advanced settings' to enable SSH. 

* Update the OS with any security patches.

    `$ sudo apt-get update`

    `$ sudo apt-get upgrage`

    `$ sudo reboot`

***
### Install required software

* Install git

    `$ sudo apt-get install git`

* Update the firmware of the RFM69 board using the instruction on [this wiki](https://wiki.openenergymonitor.org/index.php/RFM69Pi_V3#Upgrading_RFM69Pi_Firmware_Direct_from_the_Pi)

* Install NodeJS, for example, following these [instructions](http://thisdavej.com/beginners-guide-to-installing-node-js-on-a-raspberry-pi/), or in brief:

    `$ curl -sL https://deb.nodesource.com/setup_7.x | sudo -E bash -`

    `$ sudo apt-get install nodejs`

* Install Python Dev Tools

    `$ sudo apt-get install python-dev`

* Install EmonHub software from above repo

    `$ git clone https://github.com/emonhub/emonhub.git`

    `$ git clone https://github.com/emonhub/dev-emonhub.git ~/dev-emonhub && ~/dev-emonhub/install`

* Replace src files and settings file for emon hub with ones from the hub directory in this repo, the settings file is  /etc/default/emonhub ,

    `$ git clone https://github.com/horizon-institute/chariot.git`

    `$ cp -R chariot/hub/emonhub/ .`

    `$ cp emonhub/settings_file.txt /etc/default/emonhub`

* Verify that the service file for emon hub is present, if it isn't then make one (an example for init.d is in this repo)
* Clone the local-web-service files onto your pi, npm install the packages needed and add a start up service for the node app

    `$ npm install chariot/hub/local-web-service`


* Restart service and check it's running 

    `$ sudo systemctl stop emonhub.service `
    `$ sudo systemctl start emonhub.service `
    `$ sudo systemctl status emonhub.service `


* Register your pi on the installed chariot server using the mac address for interface eth0
* Verify that the dip switches on the emonTH sensors you wish to use are set according [this page](https://openenergymonitor.org/emon/modules/emonTH) - node ID 23 is for the external sensor
