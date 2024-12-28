
# Documentation

1. [Hardware](01-%E2%80%90-Hardware/). Description of the hardware I'm using.
2. [Raspberry Pi setup](02-%E2%80%90-Raspberry-Pi-Setup/). Setting up the Raspberry Pi to receive data from the Calenta Ace's CAN bus.
3. [Analysis](03-%E2%80%90-Analysis/). How I found the information I wanted from the data stream coming from the CAN bus.
4. [The scripts](04-%E2%80%90-The-scripts/). Information about the BASH shell scripts that read data from the CAN bus and write it to a JSON file.
5. [Webserver](05-%E2%80%90-Setting-up-the-Lighttpd-webserver/). Information on setting up a webserver on the Raspberry Pi. This will be used by Home Assistant (running on another machine) to retrieve the data from the Calenta Ace.
6. [Home Assistant](06-%E2%80%90-Getting-the-data-into-Home-Assistant/). How to configure Home Assistant to use the data from the boiler.
