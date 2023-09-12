```
dd if=/dev/zero of=/swapfile count=40960 bs=1MiB
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
swapon -s
free -m
```