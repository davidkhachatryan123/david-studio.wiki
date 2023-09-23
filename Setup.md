This page covers the setup of your computer.

> **CONTENT**

- [Install Docker Desktop](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/wiki/setup#install-docker-desktop)
- [Configure .env file](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/wiki/setup#configure-env-file)
  - 1. [Allow external access](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/wiki/setup#1-allow-external-access)
  - 2. [Change MSSQL password](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/wiki/setup#2-change-mssql-password)
  - 3. [Configure message bus credentials](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/wiki/setup#3-configure-message-bus-credentials)
  - 4. [Change Elastic Stack configuration](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/wiki/setup#4-change-elastic-stack-configuration)
  - 5. [Specify mail server credentials](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/wiki/setup#5-specify-mail-server-credentials)
  - 6. [Change emails for sending data](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/wiki/setup#6-change-emails-for-sending-data)
  - 7. [Change default admin user credentials](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/wiki/setup#7-change-default-admin-user-credentials)
- [Build and deploy David Studio](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/wiki/setup#build-and-deploy-david-studio)
  - 1. [Clone David Studio's GitHub repo](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/wiki/setup#1-clone-david-studios-github-repo)
  - 2. [Build the application](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/wiki/setup#2-build-the-application)
  - 3. [Deploy to the local Docker host](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/wiki/setup#3-deploy-to-the-local-docker-host)
  - 4. [Check the running containers](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/wiki/setup#4-check-the-running-containers)
- [Explore the application](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/wiki/setup#explore-the-application)
  - [David Studio Website](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/wiki/setup#david-studio-website)
  - [David Studio Admin Panel](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/wiki/setup#david-studio-admin-panel)


# Install Docker Desktop

You can install Docker Desktop:

[Docker Desktop Of Windows](https://docs.docker.com/desktop/install/windows-install/)
<br>
[Docker Desktop Of Mac](https://docs.docker.com/desktop/install/mac-install/)

![](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/img/docker.png)

# Configure .env file

This file used by docker compose project to configure services and you can configure it by yourself using step-by-step instruction below:

## 1. Allow external access

This variable used for access application from external host outside you computer. Set it your computer ip address or dns name in your network.

```
# Host config
HOST: 192.168.0.100
```

## 2. Change MSSQL password

```
# MSSQL Config
SA_PASSWORD: "Q7YUZWH84Lg&"
```

## 3. Configure message bus credentials

```
# Message Bus (RabbitMQ) config
RABBITMQ_DEFAULT_USER: "user"
RABBITMQ_DEFAULT_PASS: "user12"
```

## 4. Change Elastic Stack configuration

```
# Elastic Stack
STACK_VERSION: "8.9.2"
ELASTIC_PASSWORD: "user12"
KIBANA_PASSWORD: "user12"
```

## 5. Specify mail server credentials

```
# Email config
SmtpOptions__Host: "smtp.gmail.com"
SmtpOptions__Port: "587"
SmtpOptions__Username: "main@davidstudio.com"
SmtpOptions__Password: "change-me"
```

> Note. For Gmail doesn't work password, you can generate a "Secret" using the following [resource](https://support.google.com/accounts/answer/185833?hl=en).

## 6. Change emails for sending data

1. *EmailOptions__FromForIdentity*: Used to send information form Identity Server (e.g. MFA codes, Email confirmation requests and etc.).

2. *EmailOptions__FromForAnswer*: Used to send answers for customers messages (e.g. for contact page requests).

```
EmailOptions__FromForIdentity: "authorization@davidstudio.com"
EmailOptions__FromForAnswer: "no-reply@davidstudio.com"
```

## 7. Change default admin user credentials

```
# Default admin user config
DefaultUser__UserName: "admin"
DefaultUser__Password: "x0aVMyf4;"
DefaultUser__Email: "demouser@davidstudio.com"
```

# Build and deploy David Studio

## 1. Clone [David Studio's GitHub repo](https://github.com/davidkhachatryan123/David-Studio)

```
git clone https://github.com/davidkhachatryan123/David-Studio.git
```

## 2. Build the application

```
docker-compose -f docker-compose.yml -f docker-compose.prod.override.yml build
```

While building the docker images should take between 15 and 30 minutes to complete, depending on the system speed.

![](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/img/docker/docker-compose-build.png)

The first time you run this command it'll take some more additional time as it needs to pull/download the dotnet/core/aspnet and SDK images, so it'll take its time.
<br><br>
When the docker-compose build command finishes, you can check out with Docker CLI the images created with the following Docker command:

```
docker images
```

![](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/img/docker/docker-images.png)

Those are the Docker images available in your local image repository.

## 3. Deploy to the local Docker host

```
docker-compose -f docker-compose.yml -f docker-compose.prod.override.yml up
```

With the above single command you deploy the whole solution into your local Docker host. After a few more seconds, when all containers are deployed, you should see something like this:

![](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/img/docker/docker-compose-up.png)

The next time you run "docker-compose up", the app will start much faster, because all base images will already be downloaded and ready to go.

To stop all container you should just press **Ctrl-C** on the above terminal.

## 4. Check the running containers

Open a new terminal to view the running containers with the following command:

```
docker ps
```

# Explore the application

## David Studio Website

Open a browser and type https://x.x.x.x/ and hit enter. You should see the SPA application like in the following screenshot:

![](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/img/david-studio/david-studio.png)

## David Studio Admin Panel

Open a browser and type https://x.x.x.x:4433/ and hit enter. You should see the SPA application like in the following screenshot:

![](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/img/david-studio/david-studio.png)
