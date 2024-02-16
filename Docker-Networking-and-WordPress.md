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

### Testing

You should now be able to access the docker through a web browser. Switch to mgmt01, open a web browser, and navigate to

```http://docker01-yourname:port#```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/8ec031b4-88eb-4394-bf08-791d8bdead8a)

It should bring you to a page displaying

```Hello world!```

This type of Container must be manually closed. Run

```docker ps```

```docker stop (psname)```

Now run ```docker ps``` once more to make sure the container is closed.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/864f739f-be17-4373-9e97-b2381e903b95)

### Dockerized WordPress

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/8f4e3bb4-7fbd-4ee8-a9ba-8a7ea63e4d84)


![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/2c12bbbe-7f80-4287-bf76-4e3e05de12d7)
