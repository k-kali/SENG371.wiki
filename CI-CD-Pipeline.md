# What is Docker?

Docker is an open-source platform for building, shipping, and running distributed applications. It is designed to make it easier to create and deploy applications using containers, which are self-contained units of software that contain all the necessary things to run the software. The main advantage of docker is the consistent environment created by running the docker container. This means that as long as the system has docker installed, the container will theoretically run, regardless of additional libraries installed on the host system. 

# Jenkins

To facilitate our CI CD pipeline we are going to use the tool Jenkins. Jenkins is an open source software that is used as a DevOps tool to create CI CD pipelines. This tool is ideal for our project as it is widely used, and is open source. 

We are going to use Jenkins to implement the CI CD pipeline which will do the following tasks:
1. Automate unit tests
2. Automate Integration tests
3. Build our application
4. Deploy our application
