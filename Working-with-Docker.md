Detailed information about Docker is here: https://docs.docker.com/get-started/
Below is enough information to get up and running with docker

Docker is a "container" as opposed to VMs.

## Difference between Virtual Machines and Containers

VM hypervisors, such as Hyper-V, KVM, and Xen, all are "based on emulating virtual hardware. That means they're fat in terms of system requirements." Containers, however, use shared operating systems. This means they are much more efficient than hypervisors in system resource terms. Instead of virtualizing hardware, containers rest on top of a single Linux instance. 

![](https://zdnet2.cbsistatic.com/hub/i/r/2017/05/08/af178c5a-64dd-4900-8447-3abd739757e3/resize/770xauto/78abd09a8d41c182a28118ac0465c914/docker-vm-container.png)

This means one thing VM hypervisors can do that containers can't is to use different operating systems or kernels. With Docker, all containers must use the same operating system and kernel.

## What is a Dockerfile

A Dockerfile contains instructions to build a container image. 
Ours is in the 'docker' branch.  https://github.com/RenjieTang/MagickTable/blob/docker/Dockerfile

## Running the container

First we build an image of the container :  `sudo docker build -t <image name> .`

To show list of all images: `sudo docker image ls`

To run the image: `sudo docker run --net=host -p 8000:8000 <image name>`

here `--net=host` means that the launched container can use the internet through your machine (the host)
`-p 8000:8000` makes port 8000 of the container map to port 8000 of your machine.

now you can just go to [localhost:8000](http://localhost:8000) and be able to see the application running