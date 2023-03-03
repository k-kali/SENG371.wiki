# What is Docker?

Docker is an open-source platform for building, shipping, and running distributed applications. It is designed to make it easier to create and deploy applications using containers, which are self-contained units of software that contain all the necessary things to run the software. The main advantage of docker is the consistent environment created by running the docker container. This means that as long as the system has docker installed, the container will theoretically run, regardless of additional libraries installed on the host system. 

We are using Docker in our CI CD pipeline to package and run our application.

# NPM

To facilitate our CI CD pipeline we are going to use the tool NPM along with Github actions.

We are going to create a workflow that uses npm to implement the following steps of the  CI CD pipeline:
1. Automate unit tests
2. Automate Integration tests
3. Build our application