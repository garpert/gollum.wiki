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