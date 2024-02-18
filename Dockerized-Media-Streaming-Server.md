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
  plex:
    container_name: plex
    image: plexinc/pms-docker
    network_mode: host
    environment:
      - TZ=(your_time_zone)
      - PLEX_CLAIM=(your_plex_claim_code)
    volumes:
      - ./database:/config
      - ./transcode:/transcode
      - ./media:/data
    restart: always
    depends_on:
      - filebrowser
  filebrowser:
    image: filebrowser/filebrowser
    container_name: filebrowser
    volumes:
      - ./media:/srv
      - ./filebrowser/filebrowser.db:/database/filebrowser.db
      - ./filebrowser/settings.json:/config/settings.json
    environment:
      - PUID=$(id -u)
      - PGID=$(id -g)
    ports:
      - 8095:80
  nginx:
    container_name: nginx
    image: nginx
    ports:
      - 80:80
    volumes:
      - ./html:/usr/share/nginx/html
```

* You will need to enter your own time zone in the 8th line.

* You will need to enter your own Plex Claim Code in the 9th line. This is necessary for linking your Plex Server with your account. You may find your token by logging into your Plex account here: https://www.plex.tv/claim/ 

