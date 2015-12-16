Gollum wikis can be run inside a Docker container on Windows, Mac or Linux. The following guide assumes minimal working knowledge of Docker.

## Prerequisite: Docker
If you don't have Docker already installed, Docker Toolbox is a convenient package of the Docker binary, VirtualBox (which is used to house containers) and a GUI called Kitematic. Download the version for your operating system here: [https://www.docker.com/docker-toolbox](https://www.docker.com/docker-toolbox)

After Docker installs, choose to launch the _Docker Quickstart Terminal_ which will automatically setup Docker and VirtualBox for the first time.

## Creating the Dockerfile
* Create a new folder on your machine to house the Dockerfile. This guide will assume `~/my-gollum-wiki`
* Create a new file in that folder with the exact name of `Dockerfile` and paste the following contents inside:
```
FROM ruby
RUN apt-get -y update && apt-get -y install libicu-dev
RUN gem install gollum
RUN gem install redcarpet org-ruby 
VOLUME /wiki
WORKDIR /wiki
CMD ["gollum", "--port", "80"]
EXPOSE 80
```

This file will instruct Docker to:
1. baseline its image from the [official Ruby repo on Docker Hub](https://hub.docker.com/_/ruby/)
2. install developer tools, gollum and its dependencies (e.g. for the GUI)
3. change the working directory of the Docker container to and provide a external symlink (for the actual OS to connect to) for a folder called `/wiki` 
4. start the gollum engine automatically on port 80
5. expose the container's port so we can connect to it on our machine

## Building the Docker image
* Open the command prompt and navigate to the folder that houses the Dockerfile, `~/my-gollum-wiki/`
* Run the following command to build an image from the Dockerfile with a _tagname_ `gollum`:
```
docker build -t gollum .
```

**TODO:** rest of the guide

**TODO:** some commentary, anyone?

```
$ docker run -v `pwd`:/wiki -p 80:80 gollum
...
```