This page walks you through our thought process and how we set up our virtual environment. 

Step 1- virtual box download
* download from https://www.virtualbox.org/
* choose pfSense as main VM

Step 2- create pfSense VM
* Open virtual box
* Click new
  Name; pfSense-firewall
  Type: BSD
  Version: FreeBSD(64bit)
Click next I said true

Step 2.1- configure VM resources
Ram:    2048 MB min, 4096 MB recommended
Processors:  1-2 vCPUs
HardDisk:    Create - VDI - Dynamically Allocated - 16-20Gb

Step 3- Configure pfSense VM networking (2 NICs) 
  pfSense must have two network interfaces 
  * WAN (external)
  * LAN (internal)
3.1
