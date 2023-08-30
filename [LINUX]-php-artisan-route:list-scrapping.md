```
php artisan route:list |grep api/job | awk '{print $3}' 
php artisan route:list |grep api/job | awk '{print $5}' 
php artisan route:list |grep api/job | awk '{print $7}'
```