Overview: this explains how we configured the virtual router and virtual switch switches in virtual box to support VLANs and inter-VLAN traffic, all configurations are fully virtual, and no physical hardware is required

1. Virtual box network set up.

Step 1- create internal networks for VLANs 

    * open virtual box
    * go to file - host network manager 
    * add internal networks for each VLAN 
       1.VLAN10-corp
       2.VLAN20-IoT
       3.VLAN30-Guest 

Step 2 - assign NICs to VMs 

   * pfSense VM: 


    1. NIC1 - NAT (WAN)
    2. NIC2 - internal network LAN/VLAN tagging 



2. pfSense VLAN and interface mapping
     * go to interfaces - assignments - VLANs
     * ensure each VLAN interface is mapped to the LAN physical interface
     * assign IP addresses for each VLAN 

3. Router (pfSense) Role

* WAN NIC: provide Internet access to all VLANs
* LAN NIC: route traffic between VLANS based on firewall rules 
* DHCP Server: assigns IP addresses to devices in each VLAN 

4. Notes 
* Keep VLAN IDs consistent between pfSense and VM NIC configs 
* Always keep setting snapshots for easy roll back if something does not work 


<img width="512" height="445" alt="Corpo DHCP" src="https://github.com/user-attachments/assets/f29b7667-62eb-4f7d-a4aa-95f51eb92e17" />



<img width="510" height="443" alt="IoT DHCP" src="https://github.com/user-attachments/assets/d57ed5c5-6e83-496c-939b-a38e42528ec4" />


<img width="510" height="448" alt="Guest DHCP" src="https://github.com/user-attachments/assets/267446bb-5b1d-4fbb-b685-6f8b07b00d58" />




