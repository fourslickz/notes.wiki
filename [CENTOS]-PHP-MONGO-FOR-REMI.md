```
yum install -y php74-php-devel php74-php-pear 
```
```
/opt/remi/php74/root/usr/bin/pecl install mongodb
```
```
echo extension=mongodb.so > /etc/opt/remi/php74/php.d/20-mongodb.ini
```
```
service php74-php-fpm restart
```