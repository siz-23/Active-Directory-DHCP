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

<img width="649" height="452" alt="image" src="https://github.com/user-attachments/assets/f4e19b6e-8907-40e6-aca8-ec2cc879a5a4" />

## Phase 2: Installing Active Directory Domain Services

<img width="510" height="398" alt="image" src="https://github.com/user-attachments/assets/682598b9-61c6-4d42-a8cf-ecdaa17f632c" />

<img width="544" height="410" alt="image" src="https://github.com/user-attachments/assets/6147c6b9-06b1-481a-b67c-46420bdce411" />
Promoting DC1 to the primary Domain Controller

Issues:
DNS was not showing the A record. Fixed with ipconfig /registerdns and Restart-Service netlogon in PowerShell.

## Phase 3: DHCP
