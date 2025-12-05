Overview: This explains how to install and configure the IDS/IPS on pfSense. BY monitoring cross-VLAN traffic, detect suspicious behavior. 

We picked Suricata because it is more modern and most people recommended it. 

# 1. Why use IDS/IPS:
* Port scans 
* Malware traffic watching
* Unauthorized cross-VLAN talk 


# 2. Install Suricata on pfSense 

Step 1 - Open pfSense Dashboard


* System - package manager - Available Packages 

Step 2- Install Suricata 

1. Search for Suricata 
2. Click Install 
3. Confirm Install 

   -- Should now see Suricata under Services -- 

# 3. Setup


* Go to Services - Suricata - Interfaces (Must configure three monitoring points)

   1. VLAN10
   2. VLAN20
   3. VLAN30 

Step 2- Add an Interface monitor 

1. Click +Add 
2. Select interface (e.g., VLAN10) 
3. Enable Suricata on this interface 
4. Save 

-- Repeat for each VLAN. -- 

# 4. Enable IDS/IPS Mode 

-- Each VLAN interface has settings --

* IDS Mode or IPS Mode 

For our VLAN we don't want to block the traffic we want to watch and monitor it 

VLAN 20 and 30 will be set to IDS 

VLAN 10 will be set to IPS 


<img width="509" height="445" alt="Sucrita Interface" src="https://github.com/user-attachments/assets/19f919bb-16a3-498e-925a-a1a12d53197c" />


 