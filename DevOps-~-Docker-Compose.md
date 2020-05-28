If your Docker application includes more than one container (for example, a webserver and database running in separate containers), building, running, and connecting the containers from separate Dockerfiles is cumbersome and time-consuming. Docker Compose solves this problem by allowing you to use a YAML file to define multi-container apps. You can configure as many containers as you want, how they should be built and connected, and where data should be stored. When the YAML file is complete, you can run a single command to build, run, and configure all of the containers.

**Docker Compose** is used to start up multiple Docker containers at the same time and automatically connect them together with some form of networking.

Doctor compose **command-line** and docker compose the **.yml** file is the combination which is used to start the multiple containers as a single service.

It is a separate CLI tool that gets installed along with Docker and it automates some of the long-winded arguments we were passing to `docker run` command.


#### Docker Compose is a three step process:
* Define your app's environment with a **Dockerfile** so it can be reproduced anywhere.
* Define the services that make up your app in **docker-compose.yml** file so they can be run together in an isolated environment.
* Run `docker-compose up` and Compose starts and runs your entire app.

#### Restart policies:
* 'no': never attempt to restart the container if it stops or crashes
* always: if container stops for any reason. always attempt to restart it
* on-failure: only restart if the container stops with an error code
* unless-stopped: always restart unless we (the developers) forcibly stop it

***
<br />






# Compose File Syntax
A **docker-compose.yml** file is organized into four sections:

**version**: specifies the Compose file syntax version. This guide will use Version 3 throughout.




