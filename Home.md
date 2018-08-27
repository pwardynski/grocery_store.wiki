Welcome to the grocery_store wiki!

DOCKER:

**docker pull mongo** - to download the latest Mongo image from Docker Hub
**docker run -it -d mongo** - run a MongoDB container
* **–it** option is used to run the container in interactive mode
* **–d** option is used to run the container as a daemon process

**docker ps** - to see the running containers
**docker run –it –link=name_of_the_already_launched_container:mongo mongo /bin/bash** - to spin up another container which will act as our client which will be used to connect to the MongoDB database
