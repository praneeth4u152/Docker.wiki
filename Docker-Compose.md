Used to run mutiple docker containers at atime
docker-compose.yml:
services:
     web:
         <img-name>
     database:
         <img-name>
...............

then docker compose can run using docker-compose up

Docker Compose is a YAML file which contains details about the services, networks, and volumes for setting up the Docker application. So, you can use Docker Compose to create multiple containers, host them and get them to communicate with each other. Each container will expose a port for communicating with other containers.