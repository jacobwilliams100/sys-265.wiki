# Initial Configuration

## Networking

```sudo nano /etc/netplan/00-installer-config.yaml```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/ac4b6bb4-b6d6-4a14-9994-06c768922e29)

```sudo netplan apply```

Now we can install network manager so we don't have to do this the clumsy way anymore.

```sudo apt install network-manager --fix-missing```

## Hostname

Run
```sudo hostnamemctl set-hostname docker01-(yourname)```
![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/621443b4-dc24-403f-8d56-e0b773b8f06b)

```sudo nano /etc/cloud/cloud.cfg```

add the highlighted line
![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/0f45ba17-fc3b-4749-9ef3-9093f036ab20)

Save, quit, and run ```sudo systemctl restart cloud-init```

## Domain suffix

```sudo nano /etc/resolv.conf```

add these lines for DNS and suffix

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/a8208343-5e46-47b8-a8bd-294985d909b2)

# #Create Sudoer
```sudo adduser(name)```
```sudo visudo```
```usermod -aG sudo (username)```
![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/9bde561a-1af4-428e-a2d7-f809516bc42b)

## Disabling root SSH
```sudo nano /etc/ssh/sshd_config```
set ```PermitRootLogin``` to ```no```
![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/da9f0614-222c-49b1-8b67-3e4954dcff1a)

```sudo systemctl restart sshd```




#Hosts file

```sudo nano /etc/hosts```




