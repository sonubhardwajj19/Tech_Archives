
* Docker containers are ephemeral by default.  Ephemeral means temporary or lasting for very short time.

* If you restart a mongo docker container, you will notice that your data goes away. 
  This is because docker containers are transitory (they don’t retain data across restarts).

# Volumes 

* Basically volume lets u retain data across restarts. 
* Docker-Volume is a mechanism used to store data outside a container's writable filesystem.
It allows data to persist even if the container is stopped, deleted, or recreated.

Remember:
- Container = Runs your application.
- Volume = Stores your important data.
- Volume = Independent of the container lifecycle


 * using volumes

  - create a volume :-  docker volume create volume_database
  - Mount the folder which actually stores the data to this volume 
    - for example in mongo, data is stored in "data/db" :- docker run -v volume_database:/data/db -p 27017:27017 mongo 



        ## Types of docker-storage

        * 1. Docker Volumes :- Recommended for persistent application data.
        Managed by Docker. Usually stored in Docker's storage area on the host.

        * 2. Bind Mounts :- Mount a specific directory or file from your host machine into a container.
        Example: Your project directory on your laptop is mounted into a container.

        * 3. tmpfs Mounts :- Store data in the host's memory (RAM), not on persistent disk.
        Data does not survive container stopping or host reboot.
        Actually stored data in RAM but also gets deleted afterwards. So basically we are using this for fast retrieval of temporary data



# Network

- In Docker, a network is a powerful feature that allows containers to communicate with each other and with the outside world.
- Docker containers can communicate with each other, but it depends on their network configuration. Consider the following example:-
   - we have one mongoDB container and then a HTTP-server container which has our server logic 
      - now the node file will have :-
         - import mongoose from "mongoose";
         - mongoose.connect("mongo://localhost:27017")  => this is the line which changes everything
           - ***localhost always refers to the environment from which the application is running*** 
           - localhost on a docker container means it's own network and not the network of the host machine

            ![networkImage](./images/net.png)


   - we need docker for :-
      1. Container-to-container communication: Backend needs to communicate with the database.
      2. External communication: Your application needs to communicate with the internet.
      3. Isolation: You may want to prevent unrelated containers from communicating with each other.
      4. Service architecture: Different application components run in separate containers but need to communicate

* How to make containers talk to each other?
  - Build the image from your Dockerfile.
  - Create a network for containers that need to communicate.
  - Run containers using your image name/tag and attach them to the network.

     - docker build -t image_tag 
     - docker network create my_custom_network
     - Start the backend process with the network attached to it => docker run -d -p 3000:3000 --name backend --network my_custom_network image_tag 
     - Start mongo on the same network => docker run -d -v volume_database:/data/db --name mongo --network my_custom_network -p 27017:27017 mongo

- Basically it means the container-name can be used as a hostname to reach another container in a user-defined Docker bridge network, Docker provides automatic DNS resolution.

## Types of docker networks
 - **Bridge** :-
    - A Bridge Network is a private network created by Docker that allows containers to communicate with each other. The default network driver for containers.
    - When you run a container without specifying a network, it's attached to a bridge network. 
    - It provides a private internal network on the host machine, and containers on the same bridge network can communicate with each other.

 - **Host** :- 
    - In a Host Network, the container directly shares the network of the Docker host machine.
    - Removes network isolation between the container and the Docker host, and uses the host's networking directly. This is useful for services that need to handle lots of traffic or need to expose many ports.

- **None** :- 
    - Container has no normal network connectivity.
    - Cannot communicate with other containers or the outside network.
    - Used when a container doesn't need networking.
- **Overlay** :- 
    - Connects containers running on different Docker hosts (machines).
    - Allows containers on different machines to communicate.
    - Commonly used with Docker Swarm (container orchestration tool used to manage and run multiple Docker containers across multiple machines (servers)).
