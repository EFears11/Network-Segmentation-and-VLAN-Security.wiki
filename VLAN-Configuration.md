Overview:
This section explains the set up of our VLANs in our pfSense environment to segment the network into separate logical departments. VLANs improve security by isolating, traffic and limiting access between different devices.

# 1. VLAN Goals
  * VLAN:10 - corporate network- staff PCs and servers
  * VLAN:20 - IoT Devices- smart devices, sensors, test clients
  * VLAN:30- guess Wi-Fi- Internet-only access with captive portal

# 2. Create.VLANs in pfSense 


<img width="511" height="448" alt="Combined Interfaces" src="https://github.com/user-attachments/assets/fdf95db3-4f45-4d76-9471-8ae0eed2bcb9" />


step 1 - access pfSense web GUI
   * open a browser on a host PC
   * navigate to the LAN IP of pfSense
   * login with admin credentials


Step 2 - navigate to VLAN set up


  * go to Interfaces - assignments - VLANs
  *  click add to create a new VLAN 

Step 3 - Configure VLANs 


VLANs 
* 10 - LAN - Tag(10) - Description (corporate network)

* 20 - LAN - Tag(20) - Description (IoT Devices) 

* 30 - LAN - Tag(30) - Description (Guest Network)

--click save and apply changes after each VLAN--

# 3. Test VLANs 
   * Connect a VM to each VLAN (Via VirtualBox Internal Network) 
   * Assign DHCP or Static IP
   * Ping the VLAN gateway from the VM to ensure connectivity 
   * Confirm that VMs in different VLANs cannot talk unless firewall rules allow it 

# 4. Notes 
   * VLAN tagging must match between pfSense and virtual switches in VirtualBox 
   * Keep VLAN IDs unique for each segment 
   * VLAN 30 (Guest) will later be restricted with a captive portal  

