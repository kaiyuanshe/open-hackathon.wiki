This document is talking about how to setup the Guacamole environment withn custom authentication
Then we can drop the “noauth” and make Guacamole‘s authentication can be controled by our OSSLAB web system;

Steps are as follows:

##Install commponents
After Ubuntu 14.04 LTS finished installation, you should install some components, like these commands:
```
sudo apt-get update
sudo apt-get install vim git maven openssh-server vnc4server
sudo apt-get install guacamole libguac-client-ssh0 libguac-client-vnc0 libguac-dev libcairo-dev libvncserver0
sudo apt-get install tomcat7
sudo apt-get install openjdk-7-jdk
```
Note：    
Never do `apt-get install guacamole-tomcat` !   
Because it would make the connection between tomcat6 and guacd very frail !     
it is better to separate them when install the two commponents!
