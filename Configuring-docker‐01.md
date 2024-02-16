# Initial Configuration

## Networking

```sudo nano /etc/netplan/00-installer-config.yaml```

and configure: 

```dhcp4: false```

```addresses: 10.0.0.12/24```

```gateway4: 10.0.5.2```

```
nameservers:
search: ['yourname.local']
addresses [10.0.5.2]
```
This will disable DHCP, set a static IP address, and designate a DNS server and domain ex

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/0f0d06eb-cd0d-47e2-85c4-d6739aac4582)

Activate new settings with ```sudo netplan apply```

Now we can install network manager so we don't have to do this the clumsy way anymore.

```sudo apt install network-manager --fix-missing```

## Hostname

Run:

```sudo hostnamemctl set-hostname docker01-(yourname)```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/621443b4-dc24-403f-8d56-e0b773b8f06b)

```sudo nano /etc/cloud/cloud.cfg```

add the highlighted line:

```hostname: docker01-yourname```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/0f45ba17-fc3b-4749-9ef3-9093f036ab20)

Save, quit, and run ```sudo systemctl restart cloud-init```

## Domain suffix
Run:

```sudo nano /etc/resolv.conf```

add these lines for DNS and suffix

```nameserver 10.0.5.2```

```domain yourname.local```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/a8208343-5e46-47b8-a8bd-294985d909b2)

## Create Sudoer

Create user:
```sudo adduser(name)```

Add user to suoders:

```usermod -aG sudo (username)```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/9bde561a-1af4-428e-a2d7-f809516bc42b)

## Disabling root SSH

Run:

```sudo nano /etc/ssh/sshd_config```

and set ```PermitRootLogin``` to ```no```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/da9f0614-222c-49b1-8b67-3e4954dcff1a)

Now run ```sudo systemctl restart sshd```

# Hosts File

Run ```sudo nano /etc/hosts```

add a new line:

```10.0.5.0 yourname.local```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/44fab741-98e7-49f2-bd4d-8d32c0196398)





