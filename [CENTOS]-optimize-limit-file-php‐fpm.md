1. Tentukan User PHP-FPM
```
ps -eo user,comm | grep php-fpm
```
2. Cek Limit Saat Ini
```
cat /proc/$(pgrep -o php-fpm)/limits | grep "Max open files"
```

3. Set Limit di Systemd (php74-php-fpm)
```
mkdir -p /etc/systemd/system/php74-php-fpm.service.d
nano /etc/systemd/system/php74-php-fpm.service.d/override.conf
```

```
[Service]
LimitNOFILE=65535
```

4. reload systemd:
```
systemctl daemon-reload
```

5. Set Limit untuk User PHP-FPM (nginx)
```
nano /etc/security/limits.conf
```

```
nginx soft nofile 65535
nginx hard nofile 65535
```

6. Reload Systemd & Restart PHP-FPM
```
systemctl daemon-reload
systemctl restart php74-php-fpm
```

7. Verifikasi Limit Baru
```
cat /proc/$(pgrep -o php-fpm)/limits | grep "Max open files"
```
