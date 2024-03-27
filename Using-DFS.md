## Installing DFS on MGMT01

Switch back to MGMT01

## Installing Remote Server Administration Tools

Run this powershell command:

```Install-WindowsFeature "RSAT-DFS-Mgmt-Con"```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/7a01a6d1-1e01-4f1d-91fd-19838fb35797)


## Adding roles

Use Server Manager->Add Roles and Features to install DFS Namespaces and DFS Replication on MGMT01

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/4ee24efa-cabe-49e4-8a21-15d93e53e225)
