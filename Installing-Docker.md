* From this point on, docker01 should be accessed via SSH from mgmt-01. This may be done natively with powershell, or with [[PuTTY]] (recommended)

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/701f9a5f-a16a-4d18-b86c-60a5e2f4c976)

```ping champlain.edu``` to test internet connection

```sudo -i``` to invoke root

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/29710fd8-4d0b-4bc1-bae6-3dbff2dbd0cf)


## Installing Docker on Ubuntu 22.04


Run ```sudo apt update``` to update existing packages.

Install prerequisite packages: ```sudo apt install apt-transport-https ca-certificates curl software-properties-common```

Add GPG for Docker repository, run: ```curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg```

Add Docker repository to APY sources: 

```echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null```

Run ```sudo apt update``` again

Designate installation from Docker repository: ```apt-cache policy docker-ce```
![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/7acb77c3-55a9-409d-9b76-022d2988206d)

Finally, we can install docker: ```sudo apt install docker-ce```

Make sure it is running with ```sudo systemctl status docker```
![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/94928fcc-9e7e-464f-8dc1-e6c9dab0971c)

## Whitelisting user for Docker

We will create a docker group for users to use docker without sudo: ```sudo usermod -aG docker ${USER}```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/95341c62-3d88-4ccf-9f0e-e4b26df1dfe3)

switch to the user with ```su - user``` and run groups to ensure the user is in the new docker group.

Docker is now installed.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/9098c9dc-aa02-47ef-93dd-6ab463e1fd86)

# Installing Docker Compose

Use the following command to download the current release of Compose: 

```sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose```

Now use this command to make it executable: ```sudo chmod +x /usr/local/bin/docker-compose```

And use ```docker-compose --version``` to see if it was successful.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/bce46143-b444-470e-9797-fe484dc50364)

## Testing
Run the following command to test docker using a simple Arch Linux container: ```docker run --rm archlinux:latest /bin/echo "HELLO SYS265 SNOWY DAYS"```

The output should be ```"HELLO SYS265 SNOWY DAYS"```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/796664b4-6c11-4b3e-a803-23d63fb1dcb0)

Run ```docker images``` to see all downloaded images

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/3a258517-b58f-40c2-b848-f28bf9df10d7)

# Docker Arch Linux Container

```cat /etc/lsb-release``` shows details about the host kernel

```echo "Current Kernel is: $(uname -a)"``` is another way to show details about the host kernel.

Perform it inside the Docker Container With
```docker run -it archlinux /bin/uname -a```

Notice how the output is different?

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/a5befda7-1b22-4ee3-a204-0b949e4892d9)

Your Docker installation is ready for more advanced applications!


