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

Run these commands to download, install, and verify the "webmin" role.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/ed37aae8-75d0-4afd-b1e1-f04ee1daa89d)

### Usage

# Webmin.yml

Create roles/webmin.yml with the following lines:

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/d14ef3ba-d451-4daa-a546-87b49ccbef9c)

Save + exit

# Reconfiguring webmin.yml

We must make a slight edit to webmin.yml for use on rocky.

Enter ```sudo nano roles/semuadmin.webmin/tasks/webmin.yml```

Switch this text from "RedHat" to "Rocky", save + quit

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/fa6305aa-c1bf-45b9-9e9e-7aefb9471376)

Now lets run the playbook! Run: ```ansible-playbook -i inventory.txt roles/webmin.yml```

This could take a long time. Be patient.
Successful results will look like this!

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/5ba3693f-18ff-40fa-869d-478403ebd821)

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/040cf5cd-924c-485f-808d-939f94976b24)

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/0c77f893-4e86-4bf9-ae41-f3eddd76f413)

This screenshot shows that mgmt01 can use the webmin web client to view ansible2’s system resource usage, network information, and more.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/81e09781-18e8-49e5-a0af-3f9ef3d7a262)

# Ansible Mini-Project: ggiinnoo Webserver

I chose to deploy an apache webserver using the Ansible Galaxy Role ggiinnoo.webserver by ggiinnoo (Gino Jansen) https://galaxy.ansible.com/ui/standalone/roles/ggiinnoo/webserver/

Installing ggiinnoo.webserver

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/0f619ef7-f9f1-4fa1-9ab9-d1d3643374d0)

ggiinnoo.webserver playbook

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/1f0b8111-d06a-4260-b999-273c104fff5a)

Running playbook

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/45ea4fab-116a-4a0b-a8c1-6ec52dc91d51)

It works!

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/5726bc96-45d1-4146-92c0-97a1267a076e)

Let's add some content!

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/71e8a44c-2a2c-4cab-9b3b-10b8c9a2e860)


