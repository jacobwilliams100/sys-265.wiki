# Successful Results of Docker Lab

***

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/8968bbfb-aeec-48a1-9a97-efe58d7b75a8)

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/fe9b68ee-c724-4047-a010-569a67fec739)

The docker01-jacob VM has been set up and configured, and can be accessed using SSH from mgmt01-jacob. We log in using a named sudoer account, and elevate to root after that. We show that docker01 has access to the internet via ping, which validates the network configuration.

***

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/e68ccbc8-4121-489c-ba29-57815c2ba7ae)

Using a command, we confirm that docker is running, confirming successful installation of the package.

***

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/7c23d291-5649-4af3-b717-2c79af7bba26)

docker01’s named sudo user “jacob” can use the “docker version” command to print information about the docker installation, which proves that the user is in a group that grants it access to docker.

***

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/2c0c06eb-0677-43bd-8858-34fe50696c25)

By running hello-world in docker, the docker package checks to see if the “hello-world” image exists locally, and because it doesn’t, it pulls from the Docker Hub, the library which we set up access to earlier. It then uses the image to create a Docker Container to run some code that prints “Hello from Docker!” and a bit of text that explains that Docker is working. The container is then deleted.

***

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/a7551e68-3672-40a4-a488-8191a015a56e)

Using the command “docker-compose –version” after installing Docker Compose, we confirm that the package has been installed, and the version is 1.29.2, build 5becea4c.

***

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/29b86899-d5c0-4b4c-a059-7154bcb69417)

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/443d3b80-925a-4368-b62b-72ace0df4e18)

We make a request to open an “archlinux:latest” Docker Container to run the command /bin/echo “HELLO 265 SNOWY DAYS”. This prints the quoted text to the command line, and then deletes the Container.

***

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/8cbfa6d6-4f45-4c7e-add6-5bb0ff7d9f03)

Running “cat /etc/lsb-release” prints the contents of a file that shows details about the host’s Linux distribution. 
Running “echo "Current Kernel is: $(uname -a)" will print “Current Kernel is:” followed by the host’s Linux kernel version and associated details.
Running “docker run -it archlinux /bin/uname -a” opens a new “archlinux” container and within it runs a command that prints the container’s Linux kernel version and associated details.

***

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/955ca5ca-49ae-475a-b283-482b14356802)

The docker “run” command retrieves an image and uses it to open a Container and run a command within. It only deletes when the command is finished. The -d suffix tells Docker to run the Container in the background to keep the host free for other tasks, and print the container ID to the command line.
https://docs.docker.com/engine/reference/commandline/container_run//

***

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/5cdb545d-8e82-40c8-a327-c917b1f77c31)

After opening access to the Container’s port (32768) on the host, we can access the dockerized web page from a web browser on another host on the local network (mgmt-01).

***

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/f545c437-575e-4100-a16c-748c17518247)

After creating compose.yaml to the designated configuration, I started the Docker Container and connected to the the hostname http://docker01.jacob/80 (80 is the HTTP port) and went through the WordPress setup to create a simple provisional Wordpress page.




