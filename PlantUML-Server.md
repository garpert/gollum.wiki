# Install local PlantUML server

These instructions have been tested on Debian Jessie and Ubuntu 14.04 LTS distributions.

    sudo apt-get install maven graphviz openjdk-7-jdk git-core  
    git clone https://github.com/plantuml/plantuml-server.git
    cd plantuml-server
    mvn package

After building the package you can start a local server using the embedded jetty server:

    mvn jetty:run

The server will then be available on *http://localhost:8080/plantuml*. 

# Run PlantUML on a server

These instructions are to run PlantUML using the default Jetty server on Ubuntu Server:

    sudo apt-get install jetty

Edit the */etc/default/jetty* file and change *NO_START* to 0 so jetty is started by default. Then copy the *plantuml.war* file generated when building the package (mvn package) to the Jetty applications folder:

    sudo cp plantuml.war /usr/share/jetty/webapps/plantuml.war
    sudo chown jetty:jetty /usr/share/jetty/webapps/plantuml.war
    sudo service restart jetty

After restarting Jetty the application will be running on the server port 8080. You can change the port and other parameters in the */etc/default/jetty* file.

# Configuring gollum-lib

If you have a remote PlantUML server and want gollum-lib to use that server for rendering diagrams you can set the server URL using the following snippet after requiring gollum-lib:

    require "gollum-lib"
    
    Gollum::Filter::PlantUML.configure do |config|
      config.url = "http://my-own-plantuml.com:8080/plantuml/png"
    end 

PlantUML can generate diagrams in PNG, SVG and TXT formats. The way you select which format you want is by replacing the last part of the URL path:

  - PNG:  http://my-own-plantuml.com:8080/plantuml/png
  - SVG:  http://my-own-plantuml.com:8080/plantuml/svg
  - TXT:  http://my-own-plantuml.com:8080/plantuml/txt 
