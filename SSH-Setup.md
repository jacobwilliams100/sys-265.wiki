## Testing

Deployer should be able to reach ansible1, the fully qualified domain, and the outer web.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/e5d4dc64-7301-4377-b188-47a230c7d720)

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/ac4c1104-69a8-4b2e-b487-7eea1d454ede)

Try elevating to root:

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/bffb613a-9220-4d8a-ac4e-4533a67faaae)

Run this command to install ansible:

```sudo apt install ansible sshpass python3-paramiko```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/e5cf3b3f-2fff-4afe-89ac-346dc97df00b)

### Sudoers file

run this command to create a sudoers file on all linux systems:

```nano /etc/sudoers.d/sys265```

Add the following text into it!

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/379715f6-c8b0-4b69-bea4-2a173b67e4e1)

Generating SSH key:

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/b721bf4c-c716-441a-873e-60b5dcccc30b)

Moving SSH Keys:

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/70a4dc3e-12d0-4042-afd4-c98c9ba0d27e)

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/53953968-efdc-45bb-af45-1e85eae60b8d)

Successful passwordless login and elevation!

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/7447862d-d27d-4abc-8edb-c62d972852aa)

