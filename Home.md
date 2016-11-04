Welcome to the Docker wiki!

In this tutorial we learn how to play with Docker and do cool stuff! 
Link to videos: https://training.docker.com/self-paced-training

#Installation
wget -qo- https://get.docker.com/ | sh

| sh: running all of the commands (shell script coming from wget) to get the docker installed with all dependencies

To test installation: sudo docker run hello-world

To add user to docker group (no need to use sudo later): sudo usermod -aG docker hojjat

then logout and login in the machine ; test the hello-world and you will see no sudo is necessary!






#Introduction

Docker: A container virtualization tech for developing shipping and running applications;

Old days: one application on an OS on a physical server;

Hypervisor-based Virtualization: Physical Server/Host OS/Hypervisor/multiple VMs with different Apps and OSs;
(Hypervisor=VM); Companises: amazon web services, rackspace; HV needs hardware allocation, Guest OS means wasted resource, and app portability not guaranteed.

Container-based virtualization: uses kernel on host OS to run multiple guest instances,called container; each container has its own root filesystem, processes, memory, devices, network ports. From outside looks like a VM, but not a VM!
No need to install guest OS; 

Layers: Physical server/Host OS/OS Kernel/App Container


#Concepts and Terminology
Docker Engine (daemon): a program which enable containers to be built, shipped and run; it uses Linux kernel namespaces and control groups; namespaces give us the isolated workspace; to be installed on host; it uses Linux kernel to manage containers;

Layers: PS/Linux OS-Linux kernel/Docker Engine/App Container

Some namespaces: PID:process isolation; NET: managing network stack; IPC ; UTS

Container ID: long and short ID
#Interface
CLI client and GUI(Kitematic)

#Images vs. Containers

Images are read-only templates to create containers; more than one images can be used; 
images are stored in a registry like ducker hub; each registry has different repositories like one for ubuntue 

#Docker Orchestration


#Commands
docker version: server is the Daemon

docker images: shows images; images specified by repository:tag where shows the version; default is latest

docker run [options] [image] [command] [tag]: 

e.g.docker run ubuntu:14.04 echo 'hello world'

docker run ubuntu:14.04 ps ax : print the PID number 

docker run -i -t ubuntu:latest /bin/bash  :it runs a bash container; -i connects docker to STDIN on the container; -t to get a pseudo terminal

docker run -it ubuntu bash

exit : to exit the user to sudo user or the container; ctrl+p+q

docker ps : list all running containers

docker ps -a : list all container run previously

docker rm [name under the port from docker ps -a]

docker run -d ubuntu  : running in detached mode (background); the long string is the container long id

docker run -id ubuntu : interactive detached mode

docker logs [container id] : to observe output of detached mode

docker run -d -P tomcat:7 : port mapping; mapping a port to 8080/tcp because tomcat uses; if you go to url:port in the browser in host you see the webserver running





