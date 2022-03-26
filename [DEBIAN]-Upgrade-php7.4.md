```
apt -y install lsb-release apt-transport-https ca-certificates 
wget -O /etc/apt/trusted.gpg.d/php.gpg https://packages.sury.org/php/apt.gpg
echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" | tee /etc/apt/sources.list.d/php.list

apt-get install php7.4-\
php7.4-bz2 \
php7.4-cgi \
php7.4-common \
php7.4-curl \
php7.4-fpm \
php7.4-gd \
php7.4-gmp \
php7.4-imagick \
php7.4-intl \
php7.4-json \
php7.4-mbstring \
php7.4-mcrypt \
php7.4-memcache \
php7.4-memcached \
php7.4-mysql \
php7.4-soap \
php7.4-uuid \
php7.4-xml \
php7.4-zip
```