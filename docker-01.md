## Initial Configuration

# Networking

```sudo nano /etc/netplan/00-installer-config.yaml```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/0d6e9da7-9281-49f6-b174-1ffafeea6e0d)

```sudo netplan apply```

Now we can install network manager so we don't have to do this the clumsy way anymore.

```sudo apt install network-manager --fix-missing```

# Hostname

Run
```sudo hostnamemctl set-hostname docker01-(yourname)```
![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/621443b4-dc24-403f-8d56-e0b773b8f06b)


