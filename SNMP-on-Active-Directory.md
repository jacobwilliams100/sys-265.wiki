# SNMP on Active Directory - From MGMT01

We must configure the firewall on AD01 to allow remote Computer Management

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/4bac56c6-ed30-4eeb-96f0-f7f14349c1eb)

Powershell into AD01

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/04f40b45-4627-439b-9978-1242e36dbd2e)

```
Enable-PSRemoting -Force
```

Now we may use Computer Management on AD01 from MGMT01. This includes managing SNMP


![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/5af5d65e-cdce-42cb-b27f-d9cf7f9b9ee7)

Configure the settings as such:

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/466a09b6-52c9-4087-8dfb-94613e2fc87c)

Make sure to restart:

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/8d83bf90-1fdc-4bd7-91a3-f0065ddf7aae)

PuTTY into NMON01-jacob and query WEB01 (make sure to include community string):

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/e6971bae-5e75-4c6d-96ef-fb8a86d07654)

We can see the number of lines, as well as system config information

Using tcpdump to analyze traffic will dump SNMP requests to the terminal. This shows that SNMP is working.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/db130671-671b-4ce5-b285-8eb5bf318419)
