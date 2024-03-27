## OS Setup

We need to set up 2 new server cores: dfs01 and dfs02

Power both on, and set default passwords, and use ```sconfig``` to set network configuration, hostname, and domain. You will need to use the ```firstnam.lastname-adm``` named domain user, and restart at least once.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/7c9b39a9-31c1-4148-9fb4-c5948d6f97ee)

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/fe74bd44-72f3-466d-b98b-93057af5bca2)

Don't forget to add DNS Pointer and A Records on AD01 via MGMT01

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/0b240a12-e30c-4299-822b-50691f041d07)

And add them to managed servers with Rclick All Servers -> Add Servers

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/ef8f1964-f4dc-462f-94a6-b289afe89889)

### Adding File Server Role

Use Manage->Add Roles and Features to add "File Server" and "File Server Resource Manager" roles to dfs01 and dfs02

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/d9f07921-49ec-40f9-a509-b9f8d753e2d4)

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/3fb23dd1-f153-4f08-a2ef-389d931be83f)

On both, open Computer Management

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/4832d052-4d98-4171-81bf-231bbd1d77df)

Shared Folders->Shares->Rclick->New Share

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/ca20347f-a930-4658-a293-eaa8acc32941)

set a path ```C:\(dfs1/dfs2)```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/0408d8f7-3a56-45ba-8c54-b8232bfda17d)

Pick 2nd option

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/7a91a68f-040c-4b04-92b3-5ce559edffb3)

## Using File Share

Switch to wks01 and sign in as your named domain admin account

Open powershell, and run these commands. It will create text files in the two new shares, add some text to them, and then read them back out.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/036e3b7c-7265-4195-bcf4-a3633deee0b5)

