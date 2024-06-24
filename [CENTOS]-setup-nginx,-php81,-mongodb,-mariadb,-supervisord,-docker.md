```
yum -y install https://rpms.remirepo.net/enterprise/remi-release-7.rpm
yum -y install yum-utils
yum-config-manager --disable 'remi-php*'
yum-config-manager --enable remi-php81
yum install php81-php-{cli,fpm,mysqlnd,zip,devel,gd,mbstring,curl,xml,pear,bcmath,json,opcache,redis,memcache,grpc,sysvmsg,shmop,posix,opcache,intl,devel,pear}
/opt/remi/php81/root/usr/bin/pecl install mongodb
echo extension=mongodb.so > /etc/opt/remi/php81/php.d/20-mongodb.ini
systemctl enable php81-php-fpm
systemctl start php81-php-fpm
```

```
curl -sS https://getcomposer.org/installer -o /tmp/composer-setup.php
php81 /tmp/composer-setup.php --install-dir=/usr/local/bin --filename=composer
```

```
yum install nginx
systemctl enable nginx
systemctl restart nginx
```

```
cat > /etc/yum.repos.d/MariaDB.repo << "EOF"
[mariadb]
name = MariaDB
baseurl = http://yum.mariadb.org/10.6/centos7-amd64
gpgkey=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
gpgcheck=1
EOF
```

```
yum install supervisor
systemctl enable supervisord
systemctl start supervisord
```
