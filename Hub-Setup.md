# Setting up the CharIoT Hub 

## Requirements

Hardware:
* EmonBase (Raspberry Pi + RFM69 Pi Board) with 8GB SD Card (the hub) - [Link](https://shop.openenergymonitor.com/emonbase-web-connected-base-station/) 

OR if bought separately: 
* Raspberry Pi (At least a Pi2 B model)
* Raspberry Pi power supply
* Ethernet cable
* 8GB SD Card
* RFM69 Pi Board - [Link](https://shop.openenergymonitor.com/rfm69pi-433mhz-raspberry-pi-base-station-receiver-board/) 

Sensors:
* emonTx + CT clamp(s) (electricity monitor) and/or optical sensor - [Link](https://shop.openenergymonitor.com/emontx-v3-electricity-monitoring-transmitter/) (you can only have 1 emonTx per hub, but each supports up to 4 channels)
* emonTH temperature/humidity sensors - [Link](https://shop.openenergymonitor.com/emonth-v2-temperature-humidity-node/) (you can have up to 4 per hub)

Software:
* Image for Latest lite version of Raspbian - this can be downloaded from [here](https://www.raspberrypi.org/downloads/raspbian/)
* EmonHub, available from [this github repo](https://github.com/emonhub/emonhub)
* Git
* NodeJS
* Python development tools
* Chariot hub

## Procedure

### Option 1: Ready-made. Use our Chariot-RaspberryPi image.

The simplest option is to use our the Chariot-Pi image available to download [here](https://uon.box.com/s/casecdcwa5tdtcssfnkqqz2ixxybc9os).

Three more steps are required before you can use it:

1. Before you can use it, it is strongly recommended to update/upgrade the Pi:
* Burn the image to the Raspberry Pi's MicroSD card and boot up the RPi with the card inserted.
* Connect a monitor, keyboard, and ethernet cable to the Pi, then power it up. 
* Login to the RPi -- contact us for the default password. 
* Update the OS with any security patches.

    `$ sudo apt-get update`

    `$ sudo apt-get upgrage`

    `$ sudo reboot`

2. You need to configure the URL for your webserver, so that the RPi knows where to send your data.
* Update the URL on line 13 of /home/pi/chariot/hub/local-web-service/routes/index.js to match the URL of your chariot web server (e.g., your Amazon EC2 instance).
* Register your pi on the installed chariot server (on the web app) using the mac address for interface eth0, find it using:

    `$ ifconfig eth0`

3. Configure the sensors as described below  [[here][### Sensor config]].

Done! 

***
### Option 2: Step-by-step. Build the Chariot-Pi image from scratch.

* Burn the latest [Raspbian lite image](https://www.raspberrypi.org/downloads/raspbian/) to the SD card and boot up the RPi with the sd card inserted.
* Connect a monitor, keyboard, and ethernet cable to the Pi, then power it up. 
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

* Install NodeJS, for example, following these [instructions](http://thisdavej.com/beginners-guide-to-installing-node-js-on-a-raspberry-pi/), or in brief:

    `$ curl -sL https://deb.nodesource.com/setup_7.x | sudo -E bash -`

    `$ sudo apt-get install nodejs`

* Install Python Dev Tools

    `$ sudo apt-get install python-dev`

* Install EmonHub software from above repo

_**Important**: all commands assume current location is /home/pi_

    $ git clone https://github.com/emonhub/dev-emonhub.git ~/dev-emonhub && ~/dev-emonhub/install

* Update the firmware of the RFM69 board using the instruction on [this wiki](https://wiki.openenergymonitor.org/index.php/RFM69Pi_V3#Upgrading_RFM69Pi_Firmware_Direct_from_the_Pi)

* Install chariot hub. To do so, replace files and settings file for emon hub with ones from the hub directory in this repo,

     `$ cd /home/pi`
   
    `$ git clone https://github.com/horizon-institute/chariot.git`

    `$ cp -R chariot/hub/emonhub/ .`

    `$ sudo cp emonhub/settings_file.txt /etc/default/emonhub`

* Restart service and check it's running:

    `$ sudo systemctl stop emonhub.service `

    `$ sudo systemctl start emonhub.service `

    `$ sudo systemctl status emonhub.service `

* Install the chariot local-web-service:

    `$ cd chariot/hub/local-web-service`

    `$ npm install`

* Add a start up service for the node app:
    
    `$ sudo cp /home/pi/chariot/hub/local-web-service/chariot.service /etc/systemd/system/`

    `$ sudo systemctl enable chariot.service`

* Update the URL on line 13 of /home/pi/chariot/hub/local-web-service/routes/index.js to match the URL of your chariot web server (e.g., your Amazon EC2 instance).
* Register your pi on the installed chariot server (on the web app) using the mac address for interface eth0, find it using:

    `$ ifconfig eth0`

* Enable the serial port for the radio on the raspberri pi by updating the line `enable_uart=0` to `enable_uart=1` in the file `/boot/config.txt`

    `$ sudo reboot`

The RPi is now configured and will send any data received from the sensors to your web server.

***
### Sensor config

* Set the dip switches on the emonTH sensors you wish to use are set according [this page](https://openenergymonitor.org/emon/modules/emonTH) - node ID 23 is for the external sensor.
* Insert batteries in the emonTH sensors, they are now ready to place for monitoring. 
* Connect the CT clamp to the emonTx, insert batteries, make sure the dip switches are set to 1-on, 2-off, clamp around the electricity cable you wish to monitor. 

Once the RPi is connected and booted up it will receive data from any sensors in range and push these to your server. 

Happy monitoring! 



