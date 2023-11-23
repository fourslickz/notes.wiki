```
sudo -u nginx stat /home/dvps/public_html
chmod -R 755 /home/user/public_html
gpasswd -a nginx dvps
chmod g+x /home/dvps && chmod g+x /home/dvps/public_html
nginx -s reload
```