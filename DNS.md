# Configuring DNS

## mgmt01 

Start->Server Manager->Tools->DNS Manager

DNS server is running on: ```AD01-jacob```

### Reverse Lookup Zone

Rclick reverse lookup zones->New Zone

Leave default options

Network ID: ```10.0.5```

### A Records

Go to Forward Lookup Zones -> Jacob.local
Rclick->New Host

name: ```fw01-jacob```

IP: ```10.0.5.2```

check create associated PTR record


### PTR Records

Go to the reverse lookup zone folder and refresh.

Rclick->New PTR Records for ad01, mgmt01, and wks01 using associated LAN addresses
![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/eb4594fc-0d6f-4eeb-88ae-4cb5406ee643)

restart, and relog as jacob.williams-adm

## WKS01

Control Panel->System and Security->System->Computer Name, Domain and Workgroup Settings->change settings->change

change the computer name to ```wks-jacob```

switch to domain and type ```jacob.local```

When asked for credentials, enter the ones for the -adm Domain Admin account you made in [[AD-USERS]]

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/4b1f37c5-de7e-4e20-a26d-5a3f13fc9d6b)

**IF YOU GET THE ERROR "THE SPECIFIED DOMAIN EITHER DOES NOT EXIST OR COULD NOT BE CONTACTED" DOUBLE CHECK YOUR DNS SETTINGS**


