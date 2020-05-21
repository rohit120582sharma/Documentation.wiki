Docker’s typical local workflow allows users to create images, pull images, publish images, and run containers.
* It basically involves building an image from a **Dockerfile** that consists of instructions about container configuration or image pulling from a Docker registry, like Docker hub.
* When this image is built in our Docker environment, we should be able to run the image which further creates a container.
* These runnable containers can be started, stopped, or restarted just like how we operate a virtual machine or a computer.
* Whatever manual changes are made in Dockerfile such as configurations or software installations, these changes in a container can be committed to making a new image, which can further be used for creating a container from it later.
* At last, when we want to share our image with our team or to the world, we can easily push our image into a Docker registry.
* One can easily pull this image from the Docker registry using the pull command.

***
<br />







## Docker Commands

### Image based command

```bash
# Building an image from a Docker file
# -t: to tag the image name
# -f: to configure the file path
$ Docker build -t myapp -f ./Dockerfile .

# Listing all images that are locally stored
$ docker images

# Removing named image
$ docker rmi <image-name>

# Removing unnamed images
$ docker rmi $(docker images -q -f dangling=true)
```

<br />



### Container based command

```bash
# Creating and starting a container from an image
# --name: to tag the container name
# -it: to make an interaction with a container
# -d: to detach a container on start
# -p: to publish the host IP and the host port to the container port
# -v: to define and share the volume across containers
$ docker run <image-name>
$ docker run --name <container-name> -p 3000:3000 <image-name>
$ docker run -it <image-name> sh

# Listing running containers/processes
$ docker ps

# Listing running and stopped containers
$ docker ps -a
$ docker ps --all

# Container lifecycle. These two commands are equivalent to 'docker run' command
$ docker create <image-name> # It returns a newly created <container-id>
$ docker start -a <container-id>

# Retrieving log outputs
$ docker logs <container-id>

# Inspect a container
$ docker inspect <container-id>

# Stop container
$ docker stop <container-id>
$ docker kill <container-id>

# Removing stopped container
$ docker system prune
$ docker rm <container-id>

# Execute an additional command in a running container
# -it allows us to provide input to the container
$ docker exec -it <container-id> <command>

# Getting a command prompt in a container
$ docker exec -it <container-id> sh

# Creating image out of a container. It will return a newly created image-id
# $ docker commit -c <startup-command> <container-id>
$ docker commit -c 'CMD ["redis-server"]' <container-id>
```