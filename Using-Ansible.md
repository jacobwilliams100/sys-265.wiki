## Basic Use

Run the following commands to test Ansible

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/6879131f-41e9-4031-a38d-dbb128cc0d7e)

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/d5ca20b0-98dd-40a0-8576-0a31e05e0c51)

The two green blocks of text show successful use of the command.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/a59483e8-4341-4d65-ae83-354aa13716c9)

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/0a4af492-6877-4bb4-8928-98194562161e)

### Categorizing Ansible hosts

We will edit the inventory to categorize ansible2 as "webmin"

```nano inventory.txt```

Add a line [webmin] between ansible1 and ansible2

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/c13f787c-e89f-4213-a1a2-fc713cb7f49e)

```cat inventory.txt```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/0e751d04-63fb-4854-96c9-997d9bd3a661)

This screenshot shows ansible running the “ping” command, but only on hosts categorized as [webmin] in the inventory.txt file. Notice that only a text block is generated for ansible2, the only host categorized as [webmin].

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/96870669-31d4-4ddb-b560-498256b24d20)

## Playbooks

### Webmin Playbook Installation
