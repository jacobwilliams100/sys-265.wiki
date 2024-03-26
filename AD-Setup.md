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
