# Dockerized Media Server using PLEX and File Browser

> The purpose of this project is to create a Dockerized multimedia streaming server.

> It includes three components:

> PLEX is a closed-source, multi-platform, freemium multimedia streaming server program. Its' purpose is to 

> File Browser is an open-source web-based remote file managing interface. Its' purpose is to allow the user to upload/download files to/from the PLEX server.

> Nginx is an open-source web server software. It will be used to create an HTML static web page to act as a user-friendly landing page to direct users to PLEX management, PLEX streaming, and File Browser for upload/download.

## Prerequisites:
This documentation assumes the user is running Ubuntu, and has already installed Docker and Docker-Compose. If you are starting from zero, check out [[Configuring docker‐01]] and [[Installing Docker]].

This documentation also assumes the user has a PLEX account. A free basic account can be created at https://www.plex.tv/

## Compose File:

First, navigate to the directory you want to run from, then create a new Compose file with ```nano compose.yaml```

Copy and paste the following configuration into the file:


```
version: '3'
services:
  #PLEX config
  plex:
    container_name: plex
    image: plexinc/pms-docker
    network_mode: host
    #host mode is simplest, but bridged and macvlan are also available.
    environment:
    #you need to add your own
      - TZ=(your_time_zone)
      - PLEX_CLAIM=(your_plex_claim_code)
    volumes:
      - ./database:/config
      - ./transcode:/transcode
      #Your media will go here.
      - ./media:/data
    restart: always
    depends_on:
      - filebrowser
  #FileBrowser Config:
  filebrowser:
    image: filebrowser/filebrowser
    container_name: filebrowser
    volumes:
      #These are the directories filebrowser will have access to. We are giving it access to Plex's media folder.
      - ./media:/srv
      #You will need to make these files manually, and create settings.json config:
      - ./filebrowser/filebrowser.db:/database/filebrowser.db
      - ./filebrowser/settings.json:/config/settings.json
    environment:
      - PUID=$(id -u)
      - PGID=$(id -g)
    ports:
      - 8095:80
  #Nginx Config:
  nginx:
    container_name: nginx
    image: nginx
    ports:
      #We will stick to the default HTML
      - 80:80
    volumes:
      - ./html:/usr/share/nginx/html
```

* You will need to enter your own time zone in the 8th line.

* You will need to enter your own Plex Claim Code in the 9th line. This is necessary for linking your Plex Server with your account. You may find your token by logging into your Plex account here: https://www.plex.tv/claim/ 

Alternatively, you can simply pull this Compose file from Github with the command:

```git https://github.com/jacobwilliams100/sys-265/blob/main/compose.yaml```

But remember, you still need to input your own time zone and Plex Claim Code with nano.

When finished, save + quit.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/2f4b153c-c117-46f8-8506-9403fc5e5851)


## File Browser Configuration

A couple files need to be manually configured for File Browser to function properly.

Run ```mkdir filebrowser```

```touch /filebrowser/filebrowser.db```

```nano /filebrowser/settings.json```

paste the following configuration; save and quit

```
{
  "port": 80,
  "baseURL": "",
  "address": "",
  "log": "stdout",
  "database": "/database/filebrowser.db",
  "root": "/srv"
}
```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/3410b1a6-a2ed-4dad-bd81-0543d7ee742b)

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/83dc8d2d-a5ce-44fb-bd3d-61d537deca8f)

## Nginx Configuration

We need to create a basic landing page for the Nginx web server. This will act as a homepage for the media server.

Run ```mkdir html```

```nano html/index.html```

paste the following HTML code, but ensure you replace "docker01-jacob" with your own domain hostname or IP address. Note the port numbers for the two applications: 32400 for Plex and 8095 for File Browser.

Save and quit.

```
<!DOCTYPE HTML>
<html>
<head>
<title>Media Server Home</title>
<body>
<center>
<h1>Media Server Homepage</h1>
<h2><a href="http://docker01-jacob:32400/web">Access Plex</a></h2>
<h2><a href="http://docker01-jacob:8095/web">Media Upload/Download</a></h2>
</center>
</body>
</html>
```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/14ecc09c-ab43-4bb4-b263-3b3b03ff719e)

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/cc7a1501-e959-42f8-ab19-ac2570c36613)

## Starting the server

We are now ready to start the system. Run ```docker compose up -d```

In my case, I had to run it again with the ```--remove-orphans``` extension to delete an unused nginx container from a previous project that was interfering with this one.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/a51871d3-ce18-4212-ab02-d541a61f1d95)

## Configuring PLEX

On a local GUI host (such as mgmt01 or wks01) use a web browser to navigate to http://(hostname)/

Replace hostname with the Docker host's hostname or local IP address.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/0debfa64-c77e-448f-bea2-2cf711957381)

This will be used as the landing page for the streaming server. 

Click on the first link: "Access Plex"

You will need to log in before proceeding with setup. This must be the same account that you configured compose.yaml's Claim Token with.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/57239c06-f07e-4fc0-a09e-a2bd434bca40)

Click "got it"

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/dd80b35c-e2b8-42ba-aa0f-f9d3be4c3a0e)

PLEX is a freemium service. You can pay for the features if you want, but this tutorial expects that you are using the free version. Click "X" and proceed.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/b5ceb44c-f8e0-4d4b-b2e6-f2bf8668caae)

You can rename the server if you want, click "next"

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/31a7b36b-29f0-4b80-9fbe-47675b24dce4)

Click "Add Library"
![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/42bb4ef9-5515-4155-a20c-1f19324e663b)

The "library type" is purely cosmetic, and we can add more later. In this case, we will pick "Movies" and proceed.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/26879897-8b86-49a6-b246-526f5347935c)

Browse for Media Folder

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/41992882-822a-4e92-b708-cb75f28c2bf3)

Click "data" and then "Add" (remember, this is the folder we designated in the compose.yaml file). Then "Add Library"

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/c1f52ba9-b10b-42df-bed3-f0ff680ccfc4)

Click "next"

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/7c966865-70fe-479b-b978-9dfcb679a6de)

Click "done"

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/90e68fcf-fae3-48ea-9460-cce921e33db6)

The new Plex server will be available on the left side of the screen. Click it to view its contents!

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/823d5b7e-7a1e-4356-af25-080d048c364b)

It's empty because we haven't added any media yet. Let's fix that.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/c979c1ad-b72a-481b-977a-987d5d96a93f)


## Configuring File Browser

Go back to the landing page (http://(hostname)/)

Click on the "Media Upload and Download" link

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/1c09a518-293d-4a0d-b546-78ddc6d11540)

login with the default username and password

```username: admin```

```password: admin```

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/fdb2de9a-a608-4e31-9595-d5181ea1e368)

Upon logging in, you should really change the admin password to something more secure. Go to settings->Profile settings and enter a new, secure password, and click "update". You can add other uses too, but this only covers the basic functionality.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/b6b3dc00-36e2-4cef-8a40-11f9791d0e48)

# Uploading content:

Let's add a movie to the server now! Click "My Files" then the upload button in the upper-right corner of the screen, then "file", then "select the file(s) you want to upload. Then click "Open"

In this case we are going to upload The Great Train Robbery (1903). This is a public domain movie. It is important to only use this software within your legal rights. Copyright laws vary by country. This tutorial does not in any way condone or support digital piracy.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/ecc4ff07-5177-4b22-9152-b43a650fc087)

The new file will appear here. If you want to delete a file, you can simply right click->delete icon in the upper right corner. But we aren't going to do that right now.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/fc7bbe5f-935d-49f8-9952-b85bf8107fb2)

# Media Playback

Now let's go back to the PLEX server via the landing page.

Go back to your docker server, and click on the library. The movie might not have appeared yet. By default, your Plex server will update its library every hour. This interval may be changed in settings. We can also force the server to update its library. Click "Movies" then "Library" then the three dots next to movies, then "Scan Library Files". The move you added should be visible. Click on it to see if you can view it!

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/f9bc9439-8088-4f05-8202-e6d13dc7840e)

# Credits

Special thanks to...

* Techdox's Youtube Video: [Simplify Your File Management: Easy Docker Filebrowser Setup Guide!](https://www.youtube.com/watch?v=V6kHXWKwzn8)

* Diego Asturias' Article [How to Run Plex on Docker: The Complete Guide](rapidseedbox.com/blog/plex-on-docker)

* Amin's Blog Post [Quick Web Server with Nginx on Docker Compose](https://dev.to/aminnairi/quick-web-server-with-nginx-on-docker-compose-43ol)

* [nginx](https://github.com/dockerfile/nginx)

* [File Browser](https://github.com/filebrowser/filebrowser)

* [Plex](https://github.com/plexinc/pms-docker)