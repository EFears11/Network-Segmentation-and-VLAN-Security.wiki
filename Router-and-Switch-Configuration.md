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