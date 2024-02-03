Simple Network Management Protocol uses a community string, a string that acts a plaintext password to grant access. Because they are plaintext, threat actors who can intercept traffic can read the unencrypted community string and use it to query information from SNMP servers on the network. Best practice is to install SNMPv3, which eliminated the use of community strings, and instead uses usernames and passwords to fully encrypt messages.

https://www.rapid7.com/blog/post/2016/01/27/simple-network-management-protocol-snmp-best-practices/

https://www.dnsstuff.com/snmp-community-string
