STARTING MONGO DATABASE

**docker run -d -p 27017:27017 --name mongodb mongo** - to run a container as a deamon and expose port to 27017 to the localhost wihout sample data

**docker exec -it mongodb_sample bash** - to go into bash

WITH SAMPLE DATA

**docker build -t mongo_sample .** - to build an image, and then


**docker run -d -t -p 27017:27017 --name mongodb_sample mongo_sample** - to run new container using Dockerfile rulez

**docker exec -it mongodb_sample bash** - to go into bash

USEFUL COMMANDS

**docker pull mongo** - to download the latest Mongo image from Docker Hub
**docker run -d --name name_of_container mongo** - run a MongoDB container
* **–it** option is used to run the container in interactive mode
* **–d** option is used to run the container as a daemon process

**docker ps** - to see the running containers

**docker run –it 

**docker exec -it mongodb bash** - run commend inside of the container, in this case bash

if u have bash in container, just type **mongo** to run the database client

**docker kill name_of_container** - to kill the procesing container

**docker rm name_of_container** - to remove created container
