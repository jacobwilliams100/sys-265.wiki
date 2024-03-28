1: This screenshot shows that MGMT can use PuTTY to access controller through a named sudo user, and controller can ping ansible1 and ansible2 by name, and access the web.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/8308375f-49c1-46fe-84d1-9ae91d4af817)

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/8beba0fc-8ca1-4bbd-8744-d0f2e77c1c26)

---

2: This screenshot shows that the named sudo user can elevate to the deployer user, which in turn can elevate to root. It is working as intended.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/35c7e81c-8d7a-43ee-b0f2-79cdcbe89e65)

---

3: This screenshot shows successful installation of ansible on controller.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/c72cef81-080e-465d-8e39-7f6f6a129d3c)

---

4: This screenshot shows successful passwordless login to ansible1 and ansible2 via RSA authentication. Note the passwordless elevation to root.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/7849621f-46bc-44ce-9c30-2f4a89fcd958)

---

5: This screenshot shows the use of ansible to run the pwd (print working directory) command on ansible1 and ansible2 simultaneously.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/98c2cbde-2429-4bb6-896d-fca750ebbaf8)

---

6: This screenshot shows that mgmt01 can use the webmin web client to view ansible2’s system resource usage, network information, and more.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/0152b752-d4ca-4703-8fa9-60fe1c2d35d6)

---

7: This screenshot shows the successful, error-free execution on the playbook only on ansible1, from controller.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/8795f44e-d7d8-4cb2-ab87-276288fe7a1a)

---

8: This screenshot shows the correct functionality of the Apache web server on ansible1-jacob.jacob.local. We can connect to it via a web browser from wks01.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/518ff85f-4c73-41d5-ada8-351f997211ee)

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/3b382563-c722-4c44-8604-e738142df161)

---

9:This screenshot shows that controller is able to SSH into mgmt01, meaning SSH server was installed and is running correctly on mgmt01.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/20e6674e-66b1-455e-997e-49ebce836b45)

---

10: This screenshot shows a successful win_ping from controller to mgmt01, showing that ansible is working on it.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/cc749a1a-3f74-4e35-8601-9d6697c34206)

---

11: This screenshot shows a successful win_ping from controller to mgmt01 AND wks01. This works because they both have a named admin account with the same password.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/47db817b-d742-4e8b-8825-5aede12ec9d4)

---

12: This screenshot shows the playbook to install Firefox and 7zip on Windows using Chocolatey.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/e7fc2e97-e762-44b7-86c7-bd4e92e9069f)

This screenshot shows successful installation of Firefox and 7zip on mgmt01 and wks01 via Ansible playbook.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/f9bc1739-7570-4f9a-950c-c3a17ae2ab5d)

---

13. This screenshot shows that after SSH’ing back into mgmt01 and using PowerShell to query Chocolatey’s installed packages, we can see that 7-Zip, Firefox, and Notepad++ have been installed by Chocolatey.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/8ae3b5db-1b48-4d79-a509-e55db1dfef00)

