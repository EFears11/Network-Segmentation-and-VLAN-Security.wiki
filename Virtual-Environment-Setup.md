# This page walks you through our thought process and how we set up our virtual environment. 

# Step 1- virtual box download
* download from https://www.virtualbox.org/
* choose pfSense as main VM

## Step 2- create pfSense VM

* Open virtual box
* Click new
  Name; pfSense-firewall
  Type: BSD
  Version: FreeBSD(64bit)
Click next

Step 2.1- configure VM resources
Ram:    2048 MB min, 4096 MB recommended
Processors:  1-2 vCPUs
HardDisk:    Create - VDI - Dynamically Allocated - 16-20Gb

# Step 3- Configure pfSense VM networking (2 NICs) 
  pfSense must have two network interfaces 
  * WAN (external)
  * LAN (internal)


3.1- edit network settings


     * select your pfSense VM - click settings
     * then Network


Adapter 1 (WAN) 
   * enable network adapter
   * attached to: NAT
   * purpose: provides Internet access for pfSense

Adapter 2 (LAN)
   * Enable network adapter
   * Attached to: Internal network
   * Name: LAN
   * Purpose: isolated internal network for VLANs and client VMs


<img width="581" height="360" alt="Pf set Corpo" src="https://github.com/user-attachments/assets/3a0a55fa-0ed0-47a6-816b-974508b2e714" />

<img width="584" height="348" alt="Pf set Guest" src="https://github.com/user-attachments/assets/1abfde22-9d54-4f24-a239-01279eff7e82" />

<img width="584" height="356" alt="Pf set IoT" src="https://github.com/user-attachments/assets/ba4bd378-22d4-4f50-bc0d-e279eb0d71ac" />

<img width="586" height="352" alt="Pf set NAT" src="https://github.com/user-attachments/assets/c559928e-1825-4898-b107-6a8e66f08de4" />
