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

#config Nginx
#config uWsgi
#setup uWSGI Emperor