## Installing DFS on MGMT01

Switch back to MGMT01

## Installing Remote Server Administration Tools

Run this powershell command:

```Install-WindowsFeature "RSAT-DFS-Mgmt-Con"```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/7a01a6d1-1e01-4f1d-91fd-19838fb35797)


## Adding roles

Use Server Manager->Add Roles and Features to install DFS Namespaces and DFS Replication on MGMT01

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/4ee24efa-cabe-49e4-8a21-15d93e53e225)

And then use the same process to add the DFS replication role to dfs01 and dfs02

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/b8a0f205-a4b0-4693-9ae7-f281fb70efb4)

### DFS Console

Open DFS Management on MGMT01 (it's under tools)

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/e8ca7e0d-dc99-4676-a308-f597901569d1)

Create a new namespace

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/5e0cfc4c-b112-4479-bef4-f33cab80debb)

Put it on mgmt01

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/6796576c-3dce-4be3-bf2b-3008e960a76a)

Name it "dffshare"

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/7ccf7b81-ecbd-40ff-bf79-1cf66aee780c)

Change the permissions to the second option "All users have read and write permissions"

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/7f7210dd-a22f-4488-aeae-523d4f2cb43b)

Domain based namespace

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/3b8fac6b-f8d7-4c51-a327-66b13c458e8b)

Result should look like this

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/1c20b700-3957-40fc-8b17-a7ad49b9d0ab)

### Namespace Folder

We will test this by creating a folder in the namespace.

Click "New Folder" in the console

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/0d588db9-5a3e-4d24-832c-5351adbba1f2)

Name it SYS265, and add the paths to dfs1 and dfs2 we set up earlier.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/22179707-4692-4240-967c-724975944169)

Yes for replication

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/02f11338-7e8b-4e0e-91af-d1c941d9a115)

It will open this new Wizard, click next

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/c33e3f26-17c5-46f8-9202-8802127a0a60)

Make sure both target folders are listed. Next Again.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/2ee03f24-9cad-4f6f-a417-3649e308ac9f)

Primary member = DFS1

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/37e40acb-6429-4843-b2cb-7b3a10cd5351)

Pick Full Mesh

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/108510c4-478a-4710-ac8e-da365188fb40)

Results should look like this

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/37638564-e7a8-43db-bbeb-e54583ed20d2)

### Testing

We will test this namespace now. Switch to wks01 and open powershell

Run the following commands

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/92394b18-56b1-450f-b4dd-5f9e9d22db90)

Notice dfs2.txt is gone. This is because the contents of dfs1 are replicated across the namespace, overwriting the original contents of dfs2.

Now run these commands to show the replication of the folder's contents across both directories

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/24e28973-a0c1-4451-aa21-4e48523fd9ab)



