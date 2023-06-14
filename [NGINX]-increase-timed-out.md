nginx.conf
```
http {
    #...
        fastcgi_read_timeout 300; 
    #...
}
```
php.ini

```
request_terminate_timeout = 300
```
