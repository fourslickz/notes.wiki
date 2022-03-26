```
apt -y install lsb-release apt-transport-https ca-certificates 
wget -O /etc/apt/trusted.gpg.d/php.gpg https://packages.sury.org/php/apt.gpg
echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" | tee /etc/apt/sources.list.d/php.list

apt-get install php7.4-{bcmath,bz2,cgi,cli,common,curl,fpm,gd,gmp,imagick,intl,json,mbstring,mcrypt,memcache,memcached,mysql,readline,soap,uuid,xml,zip}
```