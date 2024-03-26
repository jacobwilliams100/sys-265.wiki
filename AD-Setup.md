## Preparation

### With GUI 

On MGMT, open server manager, Tools -> Active Directory Users and Computers

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/40b37b2c-0ba7-492b-af75-5acaedab0810)

Rclick fname.local->New->Organization Unit

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/c3867431-c16b-4ad9-a70b-d40698f5102c)

Name it "Test OU"

Now click and drag your named domain user (not admin) from the Users folder and computer WKS01-firstname into the Test OU

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/2fb4f40d-83c1-4ec2-b87b-0e0d0eef51fc)

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/bb2ee3a6-6b11-4dd8-8692-afe6343983ce)

### With PowerShell

This is also doable with PowerShell. We are going to use it to create a new OU called "Software Deploy", move the user and WKS01 into it, and delete the old OU. Run these commands in AD01 PowerShell:

```New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=fname,DC=local"```

```Move-ADObject -Identity "CN=WKS01-FNAME,OU=Test OU,DC=fname,DC=local" -TargetPath "OU=Software Deploy,DC=fname,DC=local"```

```Move-ADObject -Identity "CN=fname lname,OU=Test OU,DC=fname,DC=local" -TargetPath "OU=Software Deploy,DC=fname,DC=local"```

```Get-ADOrganizationalUnit -identity "OU=Test OU, DC=fname,DC=local" | Set-ADObject -ProtectedFromAccidentalDeletion:$false -PassThru | Remove-ADOrganizationalUnit -Confirm:$false```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/b374a90d-a9a2-4860-89a9-c33679f40ffc)

## Deploying Software via GPO

First, download the latest Putty installation msi from https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/579047fe-858f-4033-89b7-0cd11f6c3111)

# Creating Share

Use Server Manager on MGMT01 to install the "File Server Resource Manager" Role on MGMT01

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/4b65394a-5a38-4c32-bf2c-3427fad7655e)

Now on the left side of the screen, click File and Storage Services->Shares->Rclick->New Share

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/a26c824e-99b5-46d8-9357-a066312544f9)

Choose the default options, but name it "Software" and make sure you put it on MGMT01, not AD01

Rclick the new share, Open, and drag the puTTY msi from Downloads into it!

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/949caca3-38f1-42a2-9e66-6fe4ab3fdaea)

## Access from WKS01

Let's test the new share! Switch to WKS01, switch to the regular domain user, open explorer, and in the bar type \\mgmt01-fname.fname.local

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/5d79d356-a1d1-42a0-8d3c-28f525c0ee07)

You should see the software folder. Check inside and see if the installer is there!

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/51b74545-9e4e-4f32-8226-7d9cd7c746d8)
