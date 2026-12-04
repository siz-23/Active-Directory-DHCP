# Active-Directory-DHCP
Home lab documentation for an Active Directory + DHCP lab

## Phase 0
Day 1:
Ran into issues with VirtualBox and Windows Hyper-V conflicting. Windows Server VM would launch to a black screen. Switched to VMware.

<img width="517" height="451" alt="image" src="https://github.com/user-attachments/assets/5a866e21-c52c-425b-b9f8-c0998a713539" />

## Phase 1
Once the VM server was up, I changed the name of the device from WIN something to DC1 (Domain Controller 1). Next, on the local server, I clicked into Ethernet 0 to change the IP, Subnet Mask, and DNS
1. Click on Ethernet 0
2. Properties
3. IPv4
4. Set the IP address, subnet, and DNS to point to itself
5. Run ipconfig /all to see if the changes were made


