Overview- Captive Portals forces Guest VLAN users to authenticate or acknowledge an Acceptable Use Policy (AUP) before accessing the internet, his is big in airports and hotels. On VLAN30 we plan to do the same since its our guest WIFI. 

# 1. What the captive portal will do

-when a user signs onto the guest network VLAN and tries to use the internet 
* They get redircted to a login/landing page
* Guest must click "Continue" or "Accept" to proceed. 
* After acceptance, the device gains full internet access 
* They cannot access Corpo or IoT VLANs because of the firewall rules 

# 2. Step 1- Enable Captive Portal

* In pfSense WebGUI 
  
Services - Captive Portal 


Step 2 - create new zone 

click: 
* +addZone 
* Name it Guest_Portal 
* Then pick interface: VLAN30 (Guest) 
* save and continue 

# 3. Basic settings 

In new zone enable 

* Captive portal 
* Idle timeout 
* Hard timeout 
* Authentication mode 

<img width="509" height="446" alt="GuestVM CapPort" src="https://github.com/user-attachments/assets/eac35ffc-ddcd-4e99-8458-0cb92fc0a635" />
