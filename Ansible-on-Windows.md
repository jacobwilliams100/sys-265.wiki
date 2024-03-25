We will be using Ansible to automate processes on Windows, using Windows server MGMT-01.

### Install OpenSSH Service

This is extremely challenging and I tried many things including the provided instructions, official Microsoft resources, that did not work. Just follow the instructions here, under "Install "Windows for OpenSSH" using PowerShell"

https://www.saotn.org/install-openssh-in-windows-server/

When it is installed, you should be able to see it in the services list on server manager:

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/22516a3d-fe4a-4c9e-a842-9f467e4504cc)


### Set Powershell to be the Default Shell for SSH

Run these two commands:

```
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
```

```
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/df9e73d8-31c5-4978-9fcc-d7c47525c362)

### SSH into MGMT01

Now that the SSH server is running, let's see if we can SSH into MGMT01. Run this command:

```ssh firstname.lastname-adm@firstname.local@mgmt01-yourname```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/865d967e-1ac9-421e-9e72-c09d4907871b)

### Updating inventory.txt

Add the following lines to inventory.txt on deployer01:

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/20e766fe-2da6-47c3-a113-a9e8a9edb471)

### Testing

We are going to see if deployer can reach MGMT01. Run the command:

```ansible windows -i inventory.txt -m win_ping -u firstname.lastname-adm@yfirstname.local --ask-pass```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/2ee563f8-92ce-4f64-95db-338eb138469c)

