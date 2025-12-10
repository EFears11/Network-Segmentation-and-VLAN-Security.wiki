Welcome to the Segmented Network Security Project wiki!

Project Overview: 
This project demonstrates how we designed and implemented securing and segmenting networks using pfSense and it's central firewall/router. This project is fully virtualized, using virtual box and other virtual machines as clients to simulate different type of devices and end users. 

The networks include three VLANs: 

1. Corporate VLAN- trusted internal network for employees.
2. IoT VLAN - restricted devices like smart cameras or appliances
3. Guest VLAN - untrusted users with controlled Internet access via captive portal.

Project also incorporate:

* Firewall rules to enforce segmentation
* IDS/IPS (Snort/Surucata) to detect suspicious activity
* DHCP services for automatic IP assignments
* Captive portal for guest access control


# Project Purpose:
The purpose of this project is to simulate real world enterprise network security practices in a fully virtualized environment with the intent to learn network segmentation, access control, firewall and security and intrusion detection and prevention on a deeper level. 

# Chapters In Use:
There is a chapters we chose to use in this project where, Chapters: 

* 8 (Assessments/Defenses)-​

"This module begins a study of network attacks and defenses"​

* 9 (Network Security Appliances and Tech)-​

"This Module explores network security/How to build a secure​ network"​

* 11 (Wireless Network Security)-​

"This module explores wireless network security"​

# Learned skills will include:
* Deploying a pfSense firewall as the central security gateway 
* Create VLANs to isolate different network segments (Corporate, IoT, Guest)
* Configure firewall rules to control flow of traffic between (Corporate, IoT, Guest)
* Implement IDS/IPS (Snort/Suricata) to be able to detect suspicious traffic 
* Make a captive portal for the Guest network access 
* Test and verify networks connect and all security measures are up and function

-- this project is completely virtual - all work is done using virtual box and no physical hardware is required. --

# Technology Stack: 

Technology                              Purpose 


* (pfSense)                        Firewall, router, VLAN Config, IDS/IPS

* (VirtualBox)                    Virtualization platform for testing and simulation 

* (Window VMs)                     Client machines for each VLAN

* (Snort/Suricata)                 IDS/IPS

* (Web browser/ping)               Network testing and verification 

<img width="818" height="373" alt="Screenshot 2025-12-01 at 1 26 47 PM" src="https://github.com/user-attachments/assets/15f9c69b-f784-45c4-ae43-d30f071d6c3d" />


Navigation 

# 1. Virtual Environment Setup
[Virtual Environment Setup](https://github.com/EFears11/Network-Segmentation-and-VLAN-Security/wiki/Virtual-Environment-Setup)

# 2. VLAN Configuration
[VLAN Configuration](https://github.com/EFears11/Network-Segmentation-and-VLAN-Security/wiki/VLAN-Configuration)

# 3. Firewall Rules and Inter-VLAN Security
 [Firewall Rules and Inter‐VLAN Security](https://github.com/EFears11/Network-Segmentation-and-VLAN-Security/wiki/Firewall-Rules-and-Inter%E2%80%90VLAN-Security)

# 4. IDS/IPS Configuration (Snort or Suricata)
[IDS IPS configuration (Snort Suricata)](https://github.com/EFears11/Network-Segmentation-and-VLAN-Security/wiki/IDS-IPS-configuration-(Snort-Suricata))

# 5. Captive Portal for Guest VLAN
[Captive Portal for Guest VLAN](https://github.com/EFears11/Network-Segmentation-and-VLAN-Security/wiki/Captive-Portal-for-Guest-VLAN)


# 6. Router and Switch Configuration
[Router and Switch Configuration](https://github.com/EFears11/Network-Segmentation-and-VLAN-Security/wiki/Router-and-Switch-Configuration)



