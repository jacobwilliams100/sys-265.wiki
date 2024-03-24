We will be using Ansible to automate processes on Windows, using Windows server MGMT-01.

### Install OpenSSH Service

Open admin command prompt, enter:

```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
```

