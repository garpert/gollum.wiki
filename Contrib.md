# Openrc

# Docker (?)

```
$ cat > Dockerfile
FROM ruby
RUN apt-get -y update && apt-get -y install libicu-dev
RUN gem install gollum
RUN gem install redcarpet org-ruby 
VOLUME /wiki
WORKDIR /wiki
CMD ["gollum", "--port", 80]
EXPOSE 80
^Z
$ docker build -t gollum . 
...
$ docker run -v `pwd`:/wiki -p 80:80 gollum
...
```

# Systemd
If you have any questions, feel free to ping @tuftedocelot on Github or shoot an email to tuftedocelot@fastmail.fm

## As a system service
The systemd service file has two main configuration options. `User=%i` is to run the gollum process as its own user instead of root. This is incorporated via appending the username to `gollum@` when starting the service. Thus, if you created a `smeagol` user, you would start the service with `# systemctl start gollum@smeagol`.

The `ExecStart=` line names the location of the gollum executable and specifies arguments as you would if starting gollum from the terminal. All options in `gollum --help` can be placed here. For example, in my service file I use: `ExecStart=/usr/local/bin/gollum --allow-uploads --gollum-path /home/%i/wiki/ --show-all --base-path wiki`.

## As a user service
Alternatively, gollum can be made to run in a user session rather than as a user. To achieve this:

1. Remove the `User=%i` line from `gollum@.service`

2. Rename `gollum@.service` to `gollum.service`.

3. Create a folder `mkdir -p ~/.config/systemd/user/` and copy `gollum.service` to there.

4. Edit `gollum.service` as needed (location of gollum bin, extra arguments, etc)

5. Start the user service via `systemctl --user start gollum`