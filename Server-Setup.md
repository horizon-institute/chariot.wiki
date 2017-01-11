Chariot includes a bash script that will start chariot as a set of docker containers on a Mac OS X or Linux machine. Such as an [Amazon Web Service instance](https://aws.amazon.com/)

First though, [install docker compose](https://docs.docker.com/compose/install/).

[Download](https://github.com/horizon-institute/chariot/archive/master.zip) and extract chariot

 or checkout chariot, and then, in the chariot directory run:

	./start.sh

This script will walk you through the rest of the setup. It can configure chariot to run on https by specifying the domain ask if you want to run chariot https, and will get certificates for them before starting up the server.
It will take some time to start up first time. But, when it is finished CharIoT will be running.

The first time you open CharIoT in a browser, it will ask you to create an admin user for the system.