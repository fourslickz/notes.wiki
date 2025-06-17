```
gpasswd -a www-data afkab-lotim
```

***

```
sudo -u www-data stat /home/afkab-lotim/release/afkab-lotim-fe/published/index.html
```

***
```
systemctl edit php7.4-fpm.service
```
```
[Service]
ProtectHome=false
```
***

```
systemctl restart nginx
```