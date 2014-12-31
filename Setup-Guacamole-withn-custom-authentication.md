This document is talking about how to setup the Guacamole environment withn custom authentication
Then we can drop the “noauth” and make Guacamole‘s authentication can be controled by our OSSLAB web system;

Steps are as follows:

##Install commponents
After Ubuntu 14.04 LTS finished installation, you should install some components, like these commands:
```
sudo apt-get update
sudo apt-get install vim git maven openssh-server vnc4server
sudo apt-get install libguac-dev libcairo-dev libvncserver0
sudo apt-get install guacamole libguac-client-ssh0 libguac-client-vnc0 
sudo apt-get install tomcat7
sudo apt-get install openjdk-7-jdk
```
Note：    
Never do `apt-get install guacamole-tomcat` !   
Because it would make the connection between tomcat6 and guacd very frail !     
it is better to separate them when install the two commponents !

##build custom authentication project
To build the project you need to check your java and maven environment withn commands like this:
```
java -version
javac -version
mvn -version
```
Check the results wheather the versions are matched


Then download the maven project sourece codes from github withn command:
```
git clone https://github.com/grncdr/guacamole-auth-hmac.git
```
build the project withn these steps:
```
cd guacamole-auth-hmac
sudo mvn package
```
and wait until the results like this:
```
[INFO]
[INFO] --- maven-jar-plugin:2.2:jar (default-jar) @ guacamole-auth-hmac ---
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 4.027s
[INFO] Finished at: Wed Dec 31 16:50:28 CST 2014
[INFO] Final Memory: 11M/154M
[INFO] ------------------------------------------------------------------------
```
After project build successfully you will find the `guacamole-auth-hmac-1.0-SNAPSHOT.jar` in the `target` folder, this jar file will provide the authentication service

##config guacamole
Check the guacamole config file `/etc/guacamole.properties`, and edit the file like this:
```shell
# Hostname and port of guacamole proxy
guacd-hostname: 42.159.29.99
guacd-port:     4822

lib-directory: /var/lib/guacamole
auth-provider: com.stephensugden.guacamole.net.hmac.HmacAuthenticationProvider
secret-key: secret
timestamp-age-limit: 600000
```



##config guacamole

##Test withn an example
