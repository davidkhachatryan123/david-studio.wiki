<a href="https://github.com/davidkhachatryan123/David-Studio">
   <img src="https://github.com/davidkhachatryan123/David-Studio/blob/main/img/logo.png" alt="eShop logo" title="eShopOnContainers" align="right" height="60" />
</a>

# David Studio

David Studio is website of web development office.

![](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/img/david-studio/david-studio.png)

## Getting Started

Make sure you have [installed](https://docs.docker.com/docker-for-windows/install/) docker in your environment and [configured](https://github.com/davidkhachatryan123/David-Studio/wiki/setup#configure-env-file) .env file. After that, you can run the below commands and get started with the `David Studio` immediately.

```
docker-compose -f docker-compose.yml -f docker-compose.prod.override.yml up -d
```

You should be able to browse different components of the application by using the below URLs:

```
Website:     https://x.x.x.x/
Admin Panle: https://x.x.x.x:4433/
```

Below are the other avenues to setup *David Studio*.

### Basic scenario

The basic scenario can be run locally using docker-compose. Refer to these Wiki pages to Get Started:

- [Docker compose](https://github.com/davidkhachatryan123/David-Studio/wiki/setup)

### Architecture overview

This reference application is cross-platform at the server and client side.

The architecture proposes a microservice oriented architecture implementation with multiple autonomous microservices (each one owning its own data/db) and each microservice using Http as the communication protocol between the client apps and the microservices and supports asynchronous communication for data updates propagation across multiple services based on Integration Events and an Event Bus (a light message broker RabbitMQ).

## Gallery

You can look at the images of website and admin panel below:

### David Studio Website:

| | | |
|:-------------------------:|:-------------------------:|:-------------------------:|
| ![](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/img/david-studio/david-studio.png) | ![](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/img/david-studio/about.png) | ![](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/img/david-studio/top-projects.png) |
| ![](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/img/david-studio/portfolio.png) | ![](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/img/david-studio/search-box.png) | ![](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/img/david-studio/pricing.png) |
| ![](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/img/david-studio/circles.png) | ![](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/img/david-studio/contact.png) | ![](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/img/david-studio/call.png) |

<br>

### David Studio Admin Panel:

| | | |
|:-------------------------:|:-------------------------:|:-------------------------:|
| ![](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/img/admin-panel/projects.png) | ![](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/img/admin-panel/tags.png) | ![](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/img/admin-panel/top-projects.png) |
| ![](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/img/admin-panel/messages.png) | ![](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/img/admin-panel/pricing.png) | ![](https://github.com/davidkhachatryan123/David-Studio/blob/main/David-Studio/img/admin-panel/users.png) |