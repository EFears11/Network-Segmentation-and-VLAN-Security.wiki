# This page walks you through our thought process and how we set up our virtual environment. 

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


3.1- edit network settings


     * select your **pfSense VM** - ****click settings****
     * then **Network**


Adapter 1 (WAN) 
   * enable network adapter
   * attached to: NAT
   * purpose: provides Internet access for pfSense

Adapter 2 (LAN)
   * Enable network adapter
   * Attached to: Internal network
   * Name: LAN
   * Purpose: isolated internal network for VLANs and client VMs