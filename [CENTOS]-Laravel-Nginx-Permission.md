```
sudo chown -R user:www-data /path/of/your/laravel/project
```
```
sudo find /path/of/your/laravel/project -type f -exec chmod 664 {} \;
```
```
sudo find /path/of/your/laravel/project -type d -exec chmod 775 {} \;
```
sudo chgrp -R www-data storage bootstrap/cache
```
```
sudo chmod -R ug+rwx storage bootstrap/cache
```