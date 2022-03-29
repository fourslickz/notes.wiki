**UTILITIES**
```
apt -y install lsb-release apt-transport-https ca-certificates 
apt -y install net-tools
apt -y install wget
apt -y install curl
```

**PHP**
```
apt-get install php7.4-{bcmath,bz2,cgi,cli,common,curl,fpm,gd,gmp,imagick,intl,json,mbstring,mcrypt,memcache,memcached,mysql,readline,soap,uuid,xml,zip}
systemctl enable php7.4-fpm
systemctl start php7.4-fpm
```

**PHPMYADMIN**
```
cd /usr/local/src
wget https://files.phpmyadmin.net/phpMyAdmin/5.1.3/phpMyAdmin-5.1.3-english.tar.gz
tar zxvf phpMyAdmin-5.1.3-english.tar.gz
cp -r phpMyAdmin-5.1.3-english /usr/share/pma
```

**NGINX**
```
apt-get install nginx
systemctl enable nginx
systemctl start nginx
```


**MARIADB SERVER (MYSQL)**
```
apt-get install mariadb-server
systemctl enable mariadb
systemctl start mariadb
```


**COMPOSER**
```
curl -sS https://getcomposer.org/installer -o /tmp/composer-setup.php
php /tmp/composer-setup.php --install-dir=/usr/local/bin --filename=composer
```


**PYTHON-3**
```
apt-get install python3
apt-get install python3-pip
```

**FCGIWRAP**
```
apt-get install fcgiwrap
systemctl enable fcgiwrap
systemctl start fcgiwrap
systemctl status fcgiwrap
```

**SMOKEPING**
```
apt-get install smokeping
systemctl enable smokeping
systemctl start smokeping
```





**REDIS-SERVER**
```
apt-get install redis-server
systemctl enable redis-server
systemctl start redis-server
```