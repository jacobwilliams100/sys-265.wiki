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

Create a YAML configuration file for Wordpress: ```touch compose.yaml```

Copy and paste this configuration from https://github.com/docker/awesome-compose/blob/master/wordpress-mysql/compose.yaml

```
services:
  db:
    # We use a mariadb image which supports both amd64 & arm64 architecture
    image: mariadb:10.6.4-focal
    # If you really want to use MySQL, uncomment the following line
    #image: mysql:8.0.27
    command: '--default-authentication-plugin=mysql_native_password'
    volumes:
      - db_data:/var/lib/mysql
    restart: always
    environment:
      - MYSQL_ROOT_PASSWORD=somewordpress
      - MYSQL_DATABASE=wordpress
      - MYSQL_USER=wordpress
      - MYSQL_PASSWORD=wordpress
    expose:
      - 3306
      - 33060
  wordpress:
    image: wordpress:latest
    ports:
      - 80:80
    restart: always
    environment:
      - WORDPRESS_DB_HOST=db
      - WORDPRESS_DB_USER=wordpress
      - WORDPRESS_DB_PASSWORD=wordpress
      - WORDPRESS_DB_NAME=wordpress
volumes:
  db_data:
```

Save + Quit

Now start the Container with ```docker compose up -d```

See if its running using ```docker ps```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/8f4e3bb4-7fbd-4ee8-a9ba-8a7ea63e4d84)


![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/2c12bbbe-7f80-4287-bf76-4e3e05de12d7)
