Docker is a containerized platform which packages the application and all its dependencies like system tools required to run the application containing os,server etc in the form of containers . This makes docker containers to run on any platform.Docker container is nothing but application and all its dependencies.

A container gets created from docker image  . When docker image is built and run the docker container is created which is used to run the application . 

Docker Hub : it is a cloud based central repository where we can push images and retrieve for creating containers .Docker containers can run on any OS because container itself is a package of application os,network resources ,application and all other dependencies .

Check status of docker contaoner : docker ps –a --> this lists down all docker containers with their status

Docker file starts ith From keyword where its takes base image file to build desired image for containerization.
FROM: We use FROM to set the base image for subsequent instructions. In every valid Dockerfile, FROM is the first instruction.

With Docker file we enure that appication we built will run in same in all environments so that developers and operations team can handle together for prod ready environment.

RUN: We use RUN command to execute any instructions in a new layer on top of the current image. With each RUN command we add something on top of the image and use it in subsequent steps in Dockerfile.

CMD: We use CMD command to provide default values of an executing container. In a Dockerfile, if we include multiple CMD commands, then only the last instruction is used.

The Dockerfile is the source code of the Image.Once the Dockerfile is created, you build it to create the image of the container. The image is just the "compiled version" of the "source code" which is the Dockerfile.
Once you have the image of the container, you push image to docker hub(registry). The registry is like a git repository -- you can push and pull images.This image to run containers. A running container is very similar, in many aspects, to a virtual machine (but without the hypervisor).

Each instruction inside a docker file is a layer. Image is formed using set of layers .


Docker make use of OS kernal of underlying OS and containerize the application. On Windows Docker actually run with Linux container which means docker runs on top of linux virtual server inside windows

docker ps -a : lists all docker containers and their status
docker images : lists all images built
docker run <image-name> : runs image locally to create a container which pulls image from hub
docker stop <container-name> : stops container running 
docker rm <container-name> : remove exited container
docker exec <container-name> cmd : runs following cmd inside running container
docker run -d <image-name> : runs docker in detached mode means we will be back to cmd prompt
docker attach <container-name> : to get attached to running container i.w. detached
docker run -it <image-name> : interactive terminal
docker run -p 80:5000 : 80 is external port and 5000 is internal port of docker container and host will be docker host u can access
docker run -v /opt/ext/data <actualdata> mysql: mount external location to store data
docker inspect <container-name> :  to see details of container
docker logs <container-name> : to see logs of container 
