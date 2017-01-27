Chariot includes a bash script that will start chariot as a set of docker containers on a Mac OS X or Linux machine. Such as an [Amazon Web Service instance](https://aws.amazon.com/)

First though, [install docker compose](https://docs.docker.com/compose/install/). (You may have to [install docker engine](https://docs.docker.com/engine/installation/) if you're setting up the server on a Linux distribution).

Clone the chariot repository (or [download](https://github.com/horizon-institute/chariot/archive/master.zip) and extract it).

Make sure you are a member of the docker user group:

    $ usermod -a -G docker username

 and then, in the chariot directory run:

	./start.sh

This script will walk you through the rest of the setup. It can configure chariot to run on https by specifying the domain, and will get the necessary certificates before starting up the server.
It will take some time to start up first time. But, when it is finished CharIoT will be running; check it using 

    $ docker ps

Make sure to enable HTTP access for the security group your instance is associated with (e.g., add a rule in the AWS management console). 

The first time you open CharIoT in a browser, it will ask you to create an admin user for the system. 

Note: this docker app is tested to work in an Amazon EC2 instance with the following (standard) properties, 
* Ubuntu Server 16.04 LTS (HVM),EBS General Purpose (SSD) Volume Type.

