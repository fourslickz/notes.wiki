```
php artisan route:list |grep api/job | awk '{print $3}' 
php artisan route:list |grep api/job | awk '{print $5}' 
php artisan route:list |grep api/job | awk '{print $7}'
php artisan route:list |grep api/job | awk '{gsub(/HEAD/, "", $3); gsub(/\|/, "", $3); gsub(/\./,"-",$7); print tolower($3) "-" $7}'
```