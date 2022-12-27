## Getting Started

For reproducibility and safety of my macbook, im going to try to develop this application in a docker environment

[Getting started Blog](https://ddanilov.me/dockerized-cpp-build)
[Microsoft development blog on docker](https://devblogs.microsoft.com/cppblog/c-development-with-docker-containers-in-visual-studio-code/)

[Everything Docker](https://container.training/intro-selfpaced.yml.html#1) This resource should pretty much do it all if you want to learn about docker and containers, i will be exclusively using this resource as well as the two resources above for my docker development/knowledge.
## What is Docker ?

Docker is a Platform as as service that provides virtualization to run containers. A container is analogous to a VM, except it sits on top of the host operating system and doesn't virtualize the hardware resources. VM Images contain far more resources than container images, such as their own copy of an OS. VM images are often 100-1000x the size of container images and take far longer to startup and teardown. Containers provide a way to offer a reproducible filesystem, network setup, and other resources in what is known as an _Image_, this image allows for the application to be shipped and run in a container.

A very high level overview is provided [here](https://www.docker.com/resources/what-container/)

## Why/when to use Docker ?

Containers provide many benefits and open up opportunities in a variety of computing spaces. One of the benefits of containers is immediately recognizable in this application. For this C++ backend, i will be installing a small number of dependencies, such as boost, httplib, valgrind, gdb and others. Instead of downloading these onto my own host, i will have them installed into the the container, which will protect my host machine as well as allow others to develop without needing setup beyond docker and my source code. **Reproducibility** is the key advantage here, as well as security since segfaults and other memory issues will be isolated to the container.

## Getting started

## The nitty-gritty
An image is a snapshot of the filesystem/container that contains all the resources necessary to run the application. Images are often uploaded to a remote repository/artifactory where they can be downloaded for reuse. The docker engine will take the image and run it, creating a container. A container is the running instance of an image. 

This is a nice forum post that dives a little deeper into how the containers work [link](https://forums.docker.com/t/understanding-how-containers-work-at-a-low-level/102468/2)