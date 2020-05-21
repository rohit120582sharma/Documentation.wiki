**Docker Compose** is used to start up multiple Docker containers at the same time and automatically connect them together with some form of networking.

Automates some of the long-winded arguments we were passing to `docker run` command.

Doctor compose **command-line** and docker compose the **.yml** file is the combination which is used to start the multiple containers as a single service.

It is a separate CLI tool that gets installed along with Docker.

#### Docker Compose is a three step process:
* Define your app's environment with a **Dockerfile** so it can be reproduced anywhere.
* Define the services that make up your app in **docker-compose.yml** file so they can be run together in an isolated environment.
* Run `docker-compose up` and Compose starts and runs your entire app.

#### Restart policies:
* 'no': never attempt to restart the container if it stops or crashes
* always: if container stops for any reason. always attempt to restart it
* on-failure: only restart if the container stops with an error code
* unless-stopped: always restart unless we (the developers) forcibly stop it




