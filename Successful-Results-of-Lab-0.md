# Example Results

![image3](https://github.com/jacobwilliams100/sys-265/assets/157998298/59c612c6-6352-471b-83e3-f6531db55cf5)

Here, we can see that querying the active directory with the “Get-ADComputer” command  returns details from three Windows computers. We can see that each one is enabled, and lists the domain jacob.local as part of its DNS host name.
#

![image2](https://github.com/jacobwilliams100/sys-265/assets/157998298/9650815f-7b47-47ff-9d4e-4fe90256a754)

Here, we can see that using the command “Get-ADUser” to query active directory for users that start with “ja” shows the two named domain users created on MGMT01. We can see that both of them are part of the jacob.local domain. We can also see that the named admin domain user is part of the domain admins group.
#

![image1](https://github.com/jacobwilliams100/sys-265/assets/157998298/4bd9d51a-6dd8-4a6c-aa9f-df21b2459022)

We can see here that using the “Get-DnsClientServerAddress” command returns a table showing the proper address of the DNS server. Using the “GetDnsServerResourceRecord” command returns a table showing the DNS A Records created using server manager on MGMT01.
#

![image4](https://github.com/jacobwilliams100/sys-265/assets/157998298/95830ab3-84ab-4273-bfd0-ea874a508f01)

We can see here that using the Powershell “Test-NetConnection” command, we can trace the route of the IP connection to champlain.edu. It shows three hops: 10.0.5.2 is the firewall FW01’s lan interface, 10.0.17.2 is the firewall’s WAN interface, and 192.168.4.252 is the CYBER.LOCAL default gateway.
#

![image5](https://github.com/jacobwilliams100/sys-265/assets/157998298/4385eb56-f28f-425d-a788-0bc79bc59599)

Enumerating PTR records is similar to enumerating A records. We use the same “Get-DnsServerResourceRecord” command but we must specify the name of the Reverse Lookup Zone we created using DNS Manager on MGMT01. We must also specify the computer name of the machine DNS is running on, which is ad01-jacob. Lastly, we must specify that we only want to see PTR records.