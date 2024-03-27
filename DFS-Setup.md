## OS Setup

We need to set up 2 new server cores: dfs01 and dfs02

Power both on, and set default passwords, and use ```sconfig``` to set network configuration, hostname, and domain. You will need to use the ```firstnam.lastname-adm``` named domain user, and restart at least once.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/7c9b39a9-31c1-4148-9fb4-c5948d6f97ee)

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/fe74bd44-72f3-466d-b98b-93057af5bca2)

Don't forget to add DNS Pointer and A Records on AD01 via MGMT01

And add them to managed servers with Rclick All Servers -> Add Servers

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/ef8f1964-f4dc-462f-94a6-b289afe89889)
