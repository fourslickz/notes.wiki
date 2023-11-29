```
apt -y install lsb-release apt-transport-https ca-certificates net-tools
```

```
apt-get install -y php8.1-{bcmath,cgi,cli,common,curl,fpm,gd,imagick,intl,mbstring,memcache,memcached,mysql,readline,uuid,xml,zip}
```

```
curl -sS https://getcomposer.org/installer -o /tmp/composer-setup.php
php /tmp/composer-setup.php --install-dir=/usr/local/bin --filename=composer
```

```
apt-get install -y nginx
systemctl enable nginx
systemctl start nginx
```

```
sudo -u www-data stat /home/web
gpasswd -a www-data {user}
nginx -s reload
```

```
systemctl edit php8.1-fpm.service
```

```
[Service]
ProtectHome=false
```

```
apt-get install -y mariadb-server
systemctl enable mariadb
systemctl start mariadb
```

```
cd /usr/local/src
wget https://files.phpmyadmin.net/phpMyAdmin/5.1.3/phpMyAdmin-5.1.3-english.tar.gz
tar zxvf phpMyAdmin-5.1.3-english.tar.gz
cp -r phpMyAdmin-5.1.3-english /usr/share/pma
```

```
        #------------------- PHPMYADMIN ------------------------------------
        location /pma {
                alias /usr/share/pma;
                index index.php;

                location ~ \.php$ {
                    try_files $uri =404;
                    fastcgi_pass unix:/run/php/php8.1-fpm.sock;
                    index index.php;
                    fastcgi_index index.php;
                    fastcgi_param SCRIPT_FILENAME $request_filename;
                    include fastcgi_params;
                }
        }
        #------------------- PHPMYADMIN ------------------------------------
```

```
apt install certbot python3-certbot-nginx
```

```
curl -sL https://deb.nodesource.com/setup_16.x -o nodesource_setup.sh
bash nodesource_setup.sh
apt-get install -y ca-certificates curl gnupg
mkdir -p /etc/apt/keyrings
curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key | sudo gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg
NODE_MAJOR=16
echo "deb [signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_$NODE_MAJOR.x nodistro main" | sudo tee /etc/apt/sources.list.d/nodesource.list
apt-get update
apt-get install nodejs -y
node -v
```