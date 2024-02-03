REMINDER: PuTTY INTO WEB01 FROM THIS POINT ON!!

Install SNMP server:
```
sudo yum install net-snmp-utils net-snmp
```

Backup and replace config file:
```
nano etc/snmp/snmpd.conf
```
New contents:

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/90ceeaf6-af47-4f7d-8a2e-87cf47f91042)

* start and enable snmpd sercice
* systemctl status snmpd
* allow port 161 (default snmp port)

Query web01 from nmon01
![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/b8ca1e55-c784-4eda-83d8-2eb5d4c9258b)
