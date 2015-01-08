main refrence:[http://www.oschina.net/translate/serving-flask-with-nginx-on-ubuntu?cmp](http://www.oschina.net/translate/serving-flask-with-nginx-on-ubuntu?cmp)

The main steps are as fllows:

#Install component
```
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
then recreate a new file named 'osslab.conf' in the `/etc/nginx/conf.d` folder.     
The osslab file may look like:
```
server {
    listen 80 ;
    charset utf-8 ;
    server_name osslab.msopentech.cn ;

    location /guacamole/ {
        proxy_pass http://osslab.msopentech.cn:8080/ ;
        proxy_set_header Upgrade $http_upgrade;
    }

    location / { try_files $uri @yourapplication; }
    location @yourapplication {
        include uwsgi_params;
        uwsgi_pass unix:/opt/LABOSS/nginx_osslab_uwsgi.sock;
    }
}
```

then we can restart the nginx service, and do next: 
#config uWsgi
As the `osslab.conf` configed '_uwsgi_pass_' , we need to provide the .sock file.     
And the .sock file was created after uwsgi service initialed.          
So all we need is to provide a initial-config file that to init uwsgi service.          
here is an example file ： `nginx_osslab_uwsgi.ini`
```
[uwsgi]
#application's base folder
base = /opt/LABOSS/osslab/src

#python module to import
app = run
module = %(app)

home = /opt/LABOSS/venv
pythonpath = /opt/LABOSS/osslab/src

#socket file's location
socket = /opt/LABOSS/%n.sock

#permissions for the socket file
chmod-socket    = 666

#the variable that holds a flask application inside the module imported at line #6
callable = app

#location of log files
logto = /var/log/uwsgi/%n.log
```
After created the _nginx_osslab_uwsgi.ini_ file we can init the uwsgi service use these commands:
```
sudo mkdir /var/log/uwsgi
cd /opt/OSSLAB/
virtualenv venv
source venv/bin/activate
sudo pip install -r /opt/LABOSS/osslab/requirement.txt
uwsgi --ini /opt/OSSLAB/demoapp_uwsgi.ini
```
Then we can open IE to make a test , if problems happended please check the files `/var/log/uwsgi/error.log` and `/var/log/nginx/error.log`         
If everything OK , we could setup a _uWSGI Emperor_ to hold the uwsgi processes
#setup uWSGI Emperor
