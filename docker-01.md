## Initial Configuration

# Networking

```sudo nano /etc/netplan/00-installer-config.yaml```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/ac4b6bb4-b6d6-4a14-9994-06c768922e29)

```sudo netplan apply```

Now we can install network manager so we don't have to do this the clumsy way anymore.

```sudo apt install network-manager --fix-missing```

# Hostname

Run
```sudo hostnamemctl set-hostname docker01-(yourname)```
![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/621443b4-dc24-403f-8d56-e0b773b8f06b)

```sudo nano /etc/cloud/cloud.cfg```
![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/0f45ba17-fc3b-4749-9ef3-9093f036ab20)



