Gollum wikis can be run inside a Docker container on Windows, Mac or Linux. The following guide assumes minimal working knowledge of Docker.

# Install Docker via Docker Toolbox
Docker Toolbox is a convenient package of the Docker binary, VirtualBox (which is used to house containers) and a GUI called Kitematic. Download the version for your operating system here: [https://www.docker.com/docker-toolbox](https://www.docker.com/docker-toolbox)

**TODO:** rest of the guide

**TODO:** some commentary, anyone?

```
$ cat > Dockerfile
FROM ruby
RUN apt-get -y update && apt-get -y install libicu-dev
RUN gem install gollum
RUN gem install redcarpet org-ruby 
VOLUME /wiki
WORKDIR /wiki
CMD ["gollum", "--port", "80"]
EXPOSE 80
^Z
$ docker build -t gollum . 
...
$ docker run -v `pwd`:/wiki -p 80:80 gollum
...
```