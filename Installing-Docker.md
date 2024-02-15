# Installing Docker on Ubuntu 22.04

Run ```sudo apt update``` to update existing packages.

Install prerequisite packages: ```sudo apt install apt-transport-https ca-certificates curl software-properties-common```

Add GPG for Docker repository, run: ```curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg```

Add Docker repository to APY sources: ```echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null```

Run ```sudo apt update``` again

Designate installation from Docker repository: ```apt-cache policy docker-ce```
![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/7acb77c3-55a9-409d-9b76-022d2988206d)

Finally, we can install docker: ```sudo apt install docker-ce```

Make sure it is running with ```sudo systemctl status docker```
![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/94928fcc-9e7e-464f-8dc1-e6c9dab0971c)

## Whitelisting user for Docker

We will create a docker group for users to use docker without sudo: ```sudo usermod -aG docker ${USER}```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/95341c62-3d88-4ccf-9f0e-e4b26df1dfe3)

switch to the user with ```su - ${USER}``` and run groups to ensure the user is in the new docker group.

Docker is now installed.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/9098c9dc-aa02-47ef-93dd-6ab463e1fd86)

#Installing Docker Compose

