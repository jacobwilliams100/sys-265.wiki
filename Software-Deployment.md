## Setup

Install Group Policy Management Feature on mgmt01 using Server Manager->Add Roles and Features

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/f5f7e4fa-3d86-491f-ae21-b665729139de)

Now go to Tools->Group Policy Management

Go to Fores->Domains->fname.local->Rclick Software Deployment->Create a GPO

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/fcf95e51-1ebb-4b35-8f05-39b1ad6e3dde)

Name it Deploy SW

Rclick Deploy SW->Edit

Go to Computer Configuration->Policies->Software Settings->Software Installation->Rclick->New->Package

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/ba272837-d36c-4667-887e-c585297aa6bf)

Navigate to the puTTY installer in the Software share on mgmt01

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/83731e8c-e823-4e5c-b3f2-a477ad9fc926)

Assigned is good

Should look like this now

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/b87370bd-74af-472d-864b-af16d9a54801)

## Running the GPO

Switch to wks01, open command prompt, and enter:

```gpupdate /force```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/d358a351-4489-496d-b357-7466e9a42ca3)

Y - Yes Restart

PuTTY should be installed and usable now

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/f5277d1e-e572-460d-a6a9-0c1efac13f06)

### Event Viewer

Start->Search Event Viewer, open it

Windows Logs->System->Filter Current Log

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/61b40127-5abc-41d3-9a6c-bb1935de0ca9)

tick "information" and set Event Sources to "Application Management Group Policy", click ok

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/38f77f39-b562-400f-8e9d-192d37b7a211)

Should be very easy to find in the log

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/7540321b-fdb5-4f9a-9d8d-b34e6f5fc3e7)

Open powershell and enter using the instance number from the previous step.

```Get-EventLog -LogName System -InstanceID instanceno```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/fc64c163-82bd-4cd6-a5a0-d08a17899596)
