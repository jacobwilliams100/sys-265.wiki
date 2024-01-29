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


