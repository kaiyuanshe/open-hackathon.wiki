main refrence:[http://www.oschina.net/translate/serving-flask-with-nginx-on-ubuntu?cmp](http://www.oschina.net/translate/serving-flask-with-nginx-on-ubuntu?cmp)

The main steps are as fllows:

#Install component
```shell
sudo add-apt-repository ppa:nginx/stable
sudo apt-get update && sudo apt-get upgrade
sudo apt-get install build-essential python python-dev

sudo apt-get install python-setuptools
sudo easy_install pip
sudo pip install virtualenv

sudo apt-get install nginx
sudo pip install uwsgi
```
#get Osslab src
get the lateast version src from github whtin commands like this
```
cd /opt/
sudo git clone https://github.com/msopentechcn/LABOSS.git 
```
then do as the OSSLAB readme.md said to setup the web-application
but do not run the web withn `sudo python run.py`      
becaue we will start the web from starting Nginx service laterly

#config Nginx
Remove the `default` file in the `/etc/nginx/sites-enabled/` folder,      
then recreate a new file named `osslab.conf` in the `/etc/nginx/conf.d` folder.     
The osslab file may look like:
```shell
server {
    listen 80 ;
    charset utf-8 ;
    server_name osslab.msopentech.cn ;

    location /guacamole/ {
        proxy_pass http://osslab.msopentech.cn:8080/ ;
        proxy_set_header Upgrade $http_upgrade;
    }

    location / { try_files $uri @openHackathon; }
    location @openHackathon {
        include uwsgi_params;
        uwsgi_pass 127.0.0.1:5000 ;
    }
}
```

then we can restart the nginx service, and do next: 
#config uWsgi
As the `osslab.conf` configed '_uwsgi_pass_' , we need to provide the .sock file.     
And the .sock file was created after uwsgi service initialed.          
So all we need is to provide a initial-config file that to init uwsgi service.          
here is an example file ： `nginx_osslab_uwsgi.ini`
```shell
[uwsgi]
#application's base folder
base = /opt/LABOSS/osslab/src

#python module to import
app = run
module = %(app)

home = /opt/LABOSS/venv
pythonpath = /opt/LABOSS/osslab/src

#socket file's location
socket = 127.0.0.1:5000

#permissions for the socket file
chmod-socket    = 666

#the variable that holds a flask application inside the module imported at line #6
callable = app

#location of log files
logto = /var/log/uwsgi/%n.log
```
After created the _nginx_osslab_uwsgi.ini_ file we can init the uwsgi service use these commands:
```shell
sudo mkdir /var/log/uwsgi
cd /opt/OSSLAB/
virtualenv venv
source venv/bin/activate
sudo pip install -r /opt/LABOSS/osslab/requirement.txt
uwsgi --ini /opt/OSSLAB/demoapp_uwsgi.ini
```
Then we can open IE to make a test , if problems happended please check the files `/var/log/uwsgi/error.log` and `/var/log/nginx/error.log`         
If everything OK , we could setup a _demo-service_ to hold the uwsgi processes
#setup linux demo service
Create a service hanlder script in the `/etc/init.d/` folder ,named `uwsgi`.      
The file should be like this:
```shell
#!/bin/sh

PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin
DESC="uwsgi daemon"
NAME=uwsgi
DAEMON=/usr/bin/uwsgi
CONFIGFILE=/etc/opt/LABOSS/nginx_osslab_uwsgi.ini
PIDFILE=/var/run/$NAME.pid
SCRIPTNAME=/etc/init.d/$NAME
 
set -e
[ -x "$DAEMON" ] || exit 0
 
do_start() {
    $DAEMON --ini $CONFIGFILE || echo -n "uwsgi already running"
}
 
do_stop() {
    $DAEMON --stop $PIDFILE || echo -n "uwsgi not running"
    rm -f $PIDFILE
    echo "$DAEMON STOPED."
}
 
do_status() {
    ps aux|grep $DAEMON
}
 
case "$1" in
 status)
    echo -en "Status $NAME: \n"
    do_status
 ;;
 start)
    echo -en "Starting $NAME: \n"
    do_start
 ;;
 stop)
    echo -en "Stopping $NAME: \n"
    do_stop
 ;;
 *)
    echo "Usage: $SCRIPTNAME {start|stop|status}" >&2
    exit 3
 ;;
esac
 
exit 0
```
Don't forget to give promissions (755) to this scpit              
Then you can run the uwsgi process like a linux operation service with these commands
```
/etc/init.d/uwsgi start|stop|status
service uwsgi start|stop|status
```
