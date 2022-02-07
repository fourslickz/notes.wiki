**apt-get install unzip**
```
apt-get install unzip
```

**download file**
```
wget https://sourceforge.net/projects/squirrelmail/files/stable/1.4.22/squirrelmail-webmail-1.4.22.zip
```

**extract**
```
$ unzip squirrelmail-webmail-1.4.22.zip
```

**move and rename**
```
$ mv squirrelmail-webmail-1.4.22 /var/www/html/squirrelmail
```

**ganti kepemilikan**
```
$ chown -R www-data:www-data /var/www/html/squirrelmail/
```

**ganti permission**
```
$ chmod 755 -R /var/www/html/squirrelmail/
```

**edit konfigurasi squirrelmail**
```
perl /var/www/html/squirrelmail/config/conf.pl
```

![](https://www.linuxhowto.net/wp-content/uploads/2020/09/Configure-Squirrelmail-1.png)


**config vhost untuk apache**
```
<VirtualHost *:443>
    DocumentRoot "/var/www/html/squirrelmail"
    ServerName webmail.lks.com
    ServerAdmin admin@lks.com
</VirtualHost>
```


