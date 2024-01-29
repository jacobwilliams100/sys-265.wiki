# Initial Active Directory Setup

## Server Core:
IP: ```10.0.5.5```

Netmask: ```255.255.255.0```

Gateway: ```10.0.5.2```

DNS: ```10.0.5.2``` (FW01's LAN IP)

Computer Name: ad01-jacob

Set Windows Update to manual if not already.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/95a8d8c4-8a35-4fb2-971b-503dec39abba)

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/a11c7080-4c20-4a38-886b-aea8dfbe2a56)

Open powershell:
```
powershell
```

Then install Active Directory:
```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```
It must be spelled perfectly, be careful!

Then set up the forest:
```powershell
Install-ADDSForest -DomainName jacob.local
```

## MGMT01

admin command prompt -> ```sconfig```

ip: ```10.0.5.10```

gw: ```10.0.5.2``` (FW01's LAN IP)

dns: ```10.0.5.5``` (AD01's LAN IP)

hostname: ```mgmt01-jacob```

Use control panel to join jacob.local, then reboot. Make sure you log into the domain from this point on, not localhost.

# Installing Active Directory Features:

Start->Server Manager->Add Roles and Features Wizard

Role-based or feature-based installation

Pick mgmt01

skip roles

check these boxes:
* AD DS and AD LDS Tools
* DHCP Server Tools
* DNS Server Tools
* File Services Tools

Then Confirm

Back in Server Manager, click 3: Add other servers to manage

Enter AD01, click "find now", and add.
![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/bea3da44-e15a-49cb-aaa9-d23c3f0603ea)
