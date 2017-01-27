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
Docker machine is a tool that automatically provisions Docker hosts and installs the Docker Engine on them.

for installation:
https://github.com/docker/machine/releases

docker-machine create --driver virtualbox testhost  : need to have VB installed

for provisioning hosts in the cloud, for example DigitalOcean:

docker-machine create --driver digitalocean --digitalocean-access-token <your token access> --digitalocean-size 2gb testhost





#Building Images
A docker image is a layer of images: kernel(parent image)/Debian(base image)/add emacs/addApache...

all images are read only; to make it writable: add a writable layer using "docker commit"

Here we are going to install curl on an Ubuntu image and write it as a new image, named <yourname>/curl:1.0

docker commit [options] [container ID] [repository:tag]

example: 
docker run -i -t ubuntu:14.04 /bin/bash 

apt-get isntall curl

docker ps -a  : take the container ID

docker commit <container ID> <yourname>/curl:1.0

docker images : check the new image is there!


The new image has necessary libraries installed! To verify installation of library run the image and run which <library_name>

#Write a Dockerfile

Its a configuration file to build a Docker image; Its more effective compared to using docker commit

##Instruction:

`FROM ubuntu:14.04`
`RUN apt-get install vim`
`RUN apt-get install curl`

Aggregation of multiple RUN instruction using "&&":

`RUN apt-get update && apt-get install -y \ curl \ vim \ openjdk-7-jdk`

After writing the dockerfile, we have to build it:

`docker build [options] [path]`

path is build context where the files are stored, like source files;

Example:

`mkdir test`

`cd test`

`nano Dockerfile`

`put stuff in Dockerfile`

`docker build -t hojjat/testimage:1.0 .` : current dir as the context dir

`docker images` : to check the new image is there

`docker run -it hojjat/testimage:1.0 bash`  : to run the new made image

#CMD Instruction

To run shell commands when running the container. Only runs when we run the container, not building the image.

Shell Format:

`CMD ping 127.0.0.1 -c 30`

Exec Format (json array):

`CMD ['ping','127.0.0.1','-c','30']` : ping 30 times

Then build the image and run the container such as `docker run -it hojjat/testimage:1.0`. We can overwrite the CMD instruction by adding an instruction when running the container such as `docker run -it hojjat/testimage:1.0 echo 'Hello World'`

#ENTRYPOINT Instruction

You cannot overwrite the command it runs at the runtime. The runtime is passes as parameters. Replacing CMD with ENTRYPOINT in the Dockerfile such as:

`ENTRYPOINT ['ping']`

After building, we can run the container as:

`docker run hojjat/testimage:1.0 127.0.0.0.1 -c 50`

So now we are passing the arguments to the ping.

#Managing Images and Containers

`docker ps -a` : to see the containers

`docker start <container ID or Name>`  : start a container

`docker stop <container ID or Name>`  : stop a container 

`docker rm <container ID or Name>`  : delete a container (must be stopped first)

`docker rmi <image ID/repo:tag>`  : delete local images


#Getting Terminal Access to Container

To start another process/long-in inside a container:

`docker exec -i -t [container ID] /bin/bash`  : running a bash


#Docker Hub Repositories

Make an account on Docker Hub

login in the terminal as `docker login`

`docker push [repo:tag]` : local and Docker Hub repo must have same name and tag

If the local repo is not similar name to the Hub, we can rename the local as:

`docker tag [image ID] [repo:tag]` or `docker tag [local repo:tag] [Docker Hub repo:tag]` Basically the second argument is the new name.

The pushed image is under the tag tab in the hub.

`docker search image_name:latest` : To search for image_name

`docker pull image_name` : To pull image_name 

#Docker Volumes

A designated directory in the container to persist data, independent of the container life cycle.

`docker run -d -P -v /myvolume nginx:1.7` : execute a new container and mount the directory myvolume into tits file system

`docker run -i -t -v /data/src:/test/src nginx:1.7`  :  execute a new container and map the first directory from the host into the second directory in the container

Example:

docker run -d -P -v /www/website nginx

docker exec -it <ID> bash  : goes to root level; the path is there


##In Dockerfile

`VOLUME /myvol`

`VOLUME /www/website1.com /www/website2.com`

`VOLUME ["myvol1","myvol2"]`

#Container Networking

contaienr has its own IP address; 

docker run -d -p 8080:80 nginx:1.7  : map (bind) port 80 on the container to 8080 on the host

check `docker ps`; we can see the engine at host IP:port in the host;

docker run -d **-P** nginx:1.7 : automatic port allocation

Example:

`FROM ubuntu:14.04`

`RUN apt-get update`

`RUN apt-get install -y nginx`

`EXPOSE 80 443` : map these two ports to ports on the host with -P

`CMD ["nginx","-g","daemon off;"]`

##Linking containers

Secure talking between containers. The web app (container) is connected to another one (like a database container) like:

`docker run -d --name database_name postgres`  :   create the source container using the postgres 

check with `docker ps`

`docker run -d -P --name website --link database_name:db nginx`  :  create the recipient container and link it; --link: database_name:alias

If you do cat /etc/hosts; The IP address is for the ddatabse_name container. The other way is:

`docker inspect database_name | grep IPAddress`

Example for micro-service applications:

Container with Tomcat running;MySQL running,; or application on Tomcat needs to connect to MySQL

#Docker in Continues Integration

Integration of code with github and docker hub. Very useful.

#Logging

docker logs <container name>  : view the containers PID 1 process

docker logs -f <container name>  : view and follow the output (does not close the session)

docker logs -f --tail 1 <container name>

docker run -d -P -v /nginxlogs:/var/log/nginx nginx  : map a host folder to the application's application log folder in the container

docker run -d -P -v /container/logs/nginx:/var/log/nginx nginx : can access the log files in the directory

docker inspect : dumps all properties in a json 

docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <container name>

or  below to grab the IP address:

docker inspect --format '{{ .NetworkSettings.IPAddress }}' <container name>

# Start/Stop Docker daemon

If running Docker as a service:

sudo service docker stop/start/restart


Run Docker executable in daemon mode:

sudo docker -d & 

pidof docker  :  get Docker PID

send a SIGTERM to the Docker process to stop it:

`sudo kill $(pidof docker)`

#Docker daemon upstart configuration file

located in /etc/default/docker

inside the docker file:

DOCKER_OPTS to control the startup options for daemon when running as a service;

also can setup proxy in it:

export https_proxy=https://IP:PORT

We need to restart the docer for changes to take effect:

sudo service docker restart

start daemon with log level of debug and allow connections to an insecure registry at the domain of myserver.org:

DOCKER_OPTS="--log-level debug --insecure-registry myserver.org:5000"

Run docker daemon with debug log level (log written on terminal)

`sudo docker -d --log-level=debug`

Configuration in DOCKER_OPS (log output will be written to /var/log/upstart/docker.log)

`DOCKER_OPTS="--log-level debug"`

#Push and Pull Images  
docker tag image_ID salehinejad/name_image:latest(or tag) //creates new tagged image  
docker images //to see the new images  
docker login    
docker push salehinejad/name_image   

docker rmi -f image_id(or image name)  //to remove image  

docker run salehinejad/my_image //to pull and run image from repo  


#Commands
`docker version`: server is the Daemon

`docker images`: shows images; images specified by repository:tag where shows the version; default is latest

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

###Remove exited images  
    `sudo docker ps -a | grep Exit | cut -d ' ' -f 1 | xargs sudo docker rm` 

###Remove untagged images  
    `docker rmi $(docker images | grep "^<none>" | awk "{print $3}")`





