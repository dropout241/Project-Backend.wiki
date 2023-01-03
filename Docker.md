## Getting Started

For reproducibility and safety of my macbook, im going to try to develop this application in a docker environment

- [Dockerized C++ Quick start](https://ddanilov.me/dockerized-cpp-build)

- [Microsoft development blog](https://devblogs.microsoft.com/cppblog/c-development-with-docker-containers-in-visual-studio-code/)

- [Everything Docker Presentation](https://container.training/intro-selfpaced.yml.html#1) This resource should pretty much do it all if you want to learn 

about docker and containers, i will be exclusively using this resource as well as the two resources above for my docker development/knowledge.
## What is Docker ?

Docker is a Platform as as service that provides virtualization to run containers. A container is analogous to a VM, except it sits on top of the host operating system and doesn't virtualize the hardware resources. VM Images contain far more resources than container images, such as their own copy of an OS. VM images are often 100-1000x the size of container images and take far longer to startup and teardown. Containers provide a way to offer a reproducible filesystem, network setup, and other resources in what is known as an _Image_, this image allows for the application to be shipped and run in a container.

A very high level overview is provided [here](https://www.docker.com/resources/what-container/)

## Why/when to use Docker ?

Containers provide many benefits and open up opportunities in a variety of computing spaces. One of the benefits of containers is immediately recognizable in this application. For this C++ backend, i will be installing a small number of dependencies, such as boost, httplib, valgrind, gdb and others. Instead of downloading these onto my own host, i will have them installed into the the container, which will protect my host machine as well as allow others to develop without needing setup beyond docker and my source code. **Reproducibility** is the key advantage here, as well as security since segfaults and other memory issues will be isolated to the container.

## Getting started

## Components
* **Docker Container** : A running docker image, a container is created and managed by the docker daemon.
* **Docker Image** : A copy of a kernel and snapshot of the rootfs, these images can be created and downloaded from an artifactory or created by the user.
* **Docker Daemon** : The process that manages containers and runs docker images.
* **Docker CLI** : The command line interface to communicate with the docker daemon, this occurs via a RESTful API that the docker daemon listens to.
* **Docker Layer** : A layer is a set of modifications made to a base image, these layers can add, modify, or delete from the base image and layers below them, layers are stacked and can be reused across containers.
* **Dockerfile** : A Dockerfile is a build recipe for a Docker image, more on the dockerfile below.
* **.dockerignore** : An ignore file to prevent unwanted files from getting sent to the docker daemon from the docker client.

## Commands
* `docker run <image-name>` : Docker will attempt to run the provided image without an interactive shell. If it cant find the image downloaded locally, it will attempt to pull the latest from the default artifactory. (to attach an interactive shell, add `-it` to the command)
* `docker ps` : Docker Process Snapshot, lists the running docker containers and information about them.
* `docker attach <container-name>` : Attach a shell to the docker container
* `docker kill <container-id>` : Send the kill signal to the docker container
* `docker search <some keyword>` : Search docker hub remote registry for images.

## The nitty-gritty
An image is a snapshot of the filesystem/container that contains all the resources necessary to run the application. Images are often uploaded to a remote repository/artifactory where they can be downloaded for reuse. The docker engine will take the image and run it, creating a container. A container is the running instance of an image. 

Layers are an important concept, when a docker container runs, an additional layer (with read and write access) is added on top of the image (which is a base os image + layers, all of which are read-only), this is called the container layer. New images can be made by taking a snapshot of the container layer and making a new image with it stacked on the rest.

Builds are cached! so only commands with different hashes (something in the string is different) will be run, this allows us to not rebuild every time (unless we specify `--no-cache`) and it allows us to only rebuild the steps that are actually different.

```
CMD and ENTRYPOINT recap
docker run myimage executes ENTRYPOINT + CMD

docker run myimage args executes ENTRYPOINT + args (overriding CMD)

docker run --entrypoint prog myimage executes prog (overriding both)
```

This is a nice forum post that dives a little deeper into how the containers work [link](https://forums.docker.com/t/understanding-how-containers-work-at-a-low-level/102468/2)

### Bind mounting 
https://docs.docker.com/storage/bind-mounts/