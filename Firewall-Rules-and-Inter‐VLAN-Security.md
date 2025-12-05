Overview - Firewall rules enforce how each VLAN talks with the Internet, the pfSense router, and each other. This section will clearly define how our security model was developed, and how rules were set inside pfSense. 

# # 1. Security Goals 


VLAN 10- Corporate Network


      * Full Internet access
      * allowed to manage pfSense
      * allowed to reach servers
      * Blocked from IoT and Guest VLANs

VLAN 20- IoT Network


      * Internet access only
      * blocked from reaching corporate VLAN
      * blocked from reaching guest VLAN
      * cannot access pfSense WebGUI


VLAN 30- Guest Network


      * Internet access only
      * No LAN access
      * No pfSense access
      * captive portal

# # 2. Default pfSense Rule Behavior - pfSense rules apply top to bottom and run on inbound traffic on each interface.

 
       * If a packet hits a "block" rule - traffic stops
       * If no rules match - packet is blocked by pfSense's default deny rule

# 3. Configure Rules For Each VLAN 

# VLAN 10 - Corporate Network 

Rule 1: allow access to pfSense 

<img width="509" height="443" alt="Firewall alert corpo" src="https://github.com/user-attachments/assets/a0311952-55db-4b74-8607-5d1867af4b96" />


* interface: VLAN 10 
* action: Pass 
* source:VLAN 10 net
* destination: This Firewall 
* port: 443 HTTPS
* description: Allow admin access to pfSense 

Rules 2: Allow access to the Internet

* interface: VLAN 10
* action: pass
* source:VLAN10 Net
* destination: Any 
* port: Any
* description: allow Internet access

Rule 3: Block access to other VLANs

* interface: VLAN 10 
* action: Blocked
Source: VLAN10
Destination: RFC1918 networks
Description: Block access to LAN/VLANs

-- please above the ("allow Internet") rule since rules work top to bottom -- 

# VLAN 20: IoT network

Rule 1: Block IoT - corporate VLAN 

* interface: VLAN 20
* action: Block 
* source:VLAN20 Net
* destination: VLAN10
* description: Block access to corporate VLAN 

Rule 2: Block IoT - pfSense

* action: Block 
* source:VLAN20 Net
* destination: Firewall
* description: IoT device devices cannot reach router GUI 

Rule 3: Allow IoT - Internet

* action: Pass
* source:VLAN20 Net
* destination: Any 
* description: allow Internet

<img width="512" height="442" alt="Firewall alert vlan20" src="https://github.com/user-attachments/assets/ce7d2a1f-abef-467f-af53-bdd62670f2e1" />


# VLAN 30 - guest network

Rule 1: Block access to all LAN/VLAN network

* interface: VLAN 30
* action: Block 
* source:VLAN30 Net
* destination: RFC1918 Networks
* description: Guest isolated from internal VLANs


Rule 2: Block Guest - pfSense 

* action: Block 
* source:VLAN30 Net
* destination: Firewall 
* description: prevent access to pfSense admin page


Rule 3: Allow guest - Internet

* action: Pass
* source:VLAN30 Net
* destination: Any 
* description: allow Internet

<img width="509" height="447" alt="Firewall alert vlan30" src="https://github.com/user-attachments/assets/ddb71be8-20d2-44ae-8f93-c1a51447d4c2" />


# Captive portal
* terms of use
* Login page
* Guest login time
* Restrictions








