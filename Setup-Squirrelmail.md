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