```
yum install php-{imagick}
yum install ImageMagick ImageMagick-devel
yum install gcc make automake php-pear php-devel
pecl install imagick
```

```
chmod 755 /usr/lib64/php/modules/imagick.so
```

```
nano /etc/php.ini
```

```
extension=imagick.so
```

```
php -m |grep magick
```


