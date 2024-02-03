# Successful Results of Lab01

***


![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/27711d55-31cf-4070-8bc0-25417df944ea)
Here, we can see that running the nslookup command to the firewall’s lan interface (10.0.5.2) returns the hostname fw01-jacob as expected. Using the snmpwalk command on this hostname with the community string will return many values from fw01, including software version, system uptime, and the system contact and system location that we entered during setup.

***

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/5d448149-419e-4968-bb26-ceebbfe2bc97)
Here, we can see that running the nslookup command to web01’s lan interface (10.0.5.200) returns the hostname web01-jacob as expected. Using the snmpwalk command on this hostname with the community string will return relevant information from web01 including software version information, system uptime, and hostname.

***

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/cb27107d-c49e-44d5-938d-d21c0b7dc761)
Here, we show that we can successfully send SNMP queries from nmon01-jacob to ad01-jacob. The “system” query returns key system information such as hardware and software details system uptime, and system name.

***


![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/526bde5e-72f2-4596-b27e-330bdd7e0679)
On web01-jacob, we run tcpdump on port 161 (ssh). It begins listening, and we then use nmon01-jacob to snmpwalk to web01 using the community string (termite33). Web01-jacob records this activity in the terminal, where we can see the community string (termite33) displayed in plaintext.
