# Docker

Docker is an open-source platform for building, shipping, and running distributed applications. It is designed to make it easier to create and deploy applications using containers, which are self-contained units of software that contain all the necessary things to run the software. The main advantage of docker is the consistent environment created by running the docker container. This means that as long as the system has docker installed, the container will theoretically run, regardless of additional libraries installed on the host system. 

We are using Docker in our CI CD pipeline to package and run our application.

# NPM

To facilitate our CI CD pipeline we are going to use the node package manager to maintain our list of dependencies. This allows us to easily add, or remove packages as needed.

We are using NPM in our CI CD pipeline to manage our packages, and run tests on our application.

Unit tests are beginning to be implemented for different components being developed in react. The react-test library is used to test our front end components. Files have been added called [component-name].test.js, to ensure that components are being displayed and rendered as expected. 

# Github Actions

To actually run our CI/CD pipeline, we will be using github actions. Github actions allow our project to utilize free compute space to build, and push our application to DockerHub; a container repository. This will allow us to quicky, and effectively deploy our application to container-based orchestration systems such as Kubernetes, Openshift, or Nomad. As seen below, is our current pipeline, and the steps that occur at each step of the process. 

We are using Github actions to run our tests, build, and push our application to a container repository

![Github Action Pipeline](https://cdn.discordapp.com/attachments/1062802343797735495/1081343914327408720/image.png) 