# Networking With Docker

Download the files and dependencies necessary for a python web application:

```docker run -d -P training/webapp python app.py```

Now run ```docker pa``` to see what port docker is running on.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/a68a635d-683f-49f2-9699-6a8f88a1d2f0)

### Opening Docker's Port

UFW is the default firewall package on Ubuntu.

Run the following command to grant access to your Docker Container's port:

```sudo ufw allow tcp/(port#)```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/51400eb2-8cd9-4230-9cd6-c7f1ff49125f)

