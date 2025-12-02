Overview - Firewall rules enforce how each VLAN talks with the Internet, the pfSense router, and each other. This section will clearly define how our security model was developed, and how rules were set inside pfSense. 

# 1. Security Goals 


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

# 2. Default pfSense Rule Behavior - pfSense rules apply top to bottom and run on inbound traffic on each interface.

 
       * If a packet hits a "block" rule - traffic stops
       * If no rules match - packet is blocked by pfSense's default deny rule

# 3. Configure Rules For Each VLAN 

VLAN 10 - Corporate Network 

Rule 1: allow access to the Internet


* interface: VLAN 10 
* action: Passed 
* source:VLAN 10 net
* destination: This Firewall 
* port: 443 HTTPS
* description: Allow admin access to pfSense 