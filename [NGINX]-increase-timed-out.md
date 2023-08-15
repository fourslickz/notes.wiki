nginx.conf
```
http {
    #...
        fastcgi_read_timeout 300; 
    #...
}
```

***

/etc/php7.4/fpm/php.ini | /etc/php.ini
```
max_execution_time = 300       # default 30
```

***

/etc/php-fpm.d/www.conf 

```
request_terminate_timeout = 300 # default off
```

