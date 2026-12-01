 # YAML 
  - YAML is a human-readable data serialization format used to store configuration data.
  - YAML Ain't Markup Language
  - In simple words 
  - ***YAML allows us to write configuration in a structured format that is easy for humans and applications to understand.***

  ![yaml](./images/yaml.png)

# Docker compose 
 - it is a tool that allows us to define and manage multiple Docker containers using a single YAML file.
 - With Compose, you use a YAML file to configure your application's services, networks, and volumes. Then, with a single command, you can create and start all the services from your configuration.

 - Example:- Imagine you're building a web application with:
    - React (Frontend)
    - Node.js + Express (Backend)
    - MongoDB (Database)
* Normally, you would have to create and configure each container separately.
    You would need to:
    - Create containers.
    - Configure their ports.
    - Set environment variables.
    - Connect containers.
    - Manage their lifecycle.
* This becomes difficult when you have multiple containers.
    - Docker Compose solves this problem.
    - You define all your services in one file called :  ***docker-compose.yaml***
    - Docker Compose reads this file and manages the containers for you.
       ![docker-compose](./images/cmp.png)

  ### Parts of a Docker compose file
    |Part	           |Purpose|
    |------------------|-------------------------------------|
    |services	       | Defines application components|
    |build	           | Builds an image using a Dockerfile|
    |image	           | Specifies an image to use|
    |ports             | Maps host and container ports|
    |environment	   | Sets environment variables|
    |volumes	       | Provides persistent or shared storage|
    |depends_on	       | Defines service dependencies|
    |networks	       | Connects containers|
    |restart	       | Defines restart behavior|
    |command	       | Specifies the startup command|     




## Downside of docker compose
  - Docker Compose doesn't provide application-level hot reloading by itself.
  - Hot Reloading means automatically applying code changes while an application is running, without manually restarting the entire development environment.
  - Single-host limitation
  - Limited auto-scaling
  - Complexity in large applications
       
            