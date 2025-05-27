```
# selinux
setsebool -P httpd_use_nfs 1
getsebool httpd_use_nfs

# manual mount
mount -t nfs 10.130.249.148:/var/www/html/live/xxx /var/www/html/live/xxx
mount -t nfs 10.130.111.160:/var/www/html/qa/yyy /var/www/html/qa/yyy
```