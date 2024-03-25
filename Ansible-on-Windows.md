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

### Updating inventory.txt again

Add the following line to inventory.txt on deployer01:

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/048209ef-5130-4b50-bf55-4c4ee8ce97a2)

Repeat the ping command:

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/ab2b4cc6-dc5c-4e44-93fb-1ed6b9ada178)

The ping cannot reach wks01. We need to troubleshoot this.

### Ignoring Unknown Hosts

Create the file ansible.cfg with the following lines

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/1cb9e6ac-5802-43dd-b2e9-0905a8feea2f)

### Configuring wks01 for ansible

We need to make a couple quick modifications to get wks01 to work with Ansible. Luckily, this machine comes with OpenSSH installed, we simply hacve to enable it.

On wks01: start->search "services"

Find "OpenSSH SSH Server" Rclick->Enable

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/75236987-2262-4686-ada7-990547ed230e)

Open powershell, and follow the previous steps for making Powerhsell the default shell for SSH:

Run these two commands-

```
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
```

```
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```

### Try again

Switch back to controller and try the command again. The result should be successful.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/be7ca1d8-7fc4-41d3-948a-ffb08efad70e)

## Chocolatey

We are going to deploy some software on mgmt01 and wks01 using chocolatey.

Create a new playbook as shown here:

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/59368995-64a0-4d7f-98f2-ed21cc27257d)

### Installing Chocolatey on Windows

The win_chocolatey utility does not seem to be able to install chcolatey properly. I have consulted with multiple classmates on this, nobody knows why it isn't working. So We are going to install Chocolatey manually.





