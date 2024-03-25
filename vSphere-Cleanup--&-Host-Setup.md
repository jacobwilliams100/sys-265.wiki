## Deprecating old machines

We are done with web01, nmon01, and docker01 now. You may shut them down and disregard them.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/bc2c17b7-b4d0-4610-9734-19c7f1807c3d)

We have three new VMs to use with Ansible:
controller01 (Ubuntu)
ansible01 (CentOS 7)
ansible01 (Rocky Linux)

## controller01

### Network Config

Follow the ubuntu network Config setups from [[Configuring docker‐01]], but use the IPV4 address ```10.0.5.90/24``` instead

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/4528e989-2414-4026-82e2-c7948ff8d888)

Add a users firstname and deployer

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/f3072abe-5b6a-4faf-9ddf-f93aad3b1c1b)

Add to sudoers group

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/bede664f-28c3-41fb-af1f-742d8edc71bd)

## ansible01

### Net Config

Set IP address: 

```10.0.5.91/24```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/93ffff77-02f6-429e-bba1-25b8ece70f54)

Edit network adapter's config file

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/8d699a56-b3b1-4011-a203-f68085d0b386)

### Create Deployer User

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/0deaa555-845f-4806-91be-83349509da2c)

##  ansible02

### Net Config

```nmtui``` is the most intuitive way to do this on Rocky Linux

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/cdc6fa91-fb9f-41ac-b5b6-8fc05139590b)

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/449877d8-78bf-4a04-8602-aaf980896c7c)

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/d165491c-5d22-40a7-9e6b-cdb1042c8f64)

### Deployer User

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/67797d70-f51e-450b-94b3-49fe1200417d)

## DNS Records

Don't forget to add PTR and A records for the new hosts on MGMT01!

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/af0f3837-f8a8-4f0a-85c6-6e2f04d586e1)







