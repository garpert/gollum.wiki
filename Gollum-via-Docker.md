Gollum wikis can be run inside a Docker container on Windows, Mac or Linux. The following guide assumes minimal working knowledge of Docker.

## Install Docker via Docker Toolbox
Docker Toolbox is a convenient package of the Docker binary, VirtualBox (which is used to house containers) and a GUI called Kitematic. Download the version for your operating system here: [https://www.docker.com/docker-toolbox](https://www.docker.com/docker-toolbox)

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