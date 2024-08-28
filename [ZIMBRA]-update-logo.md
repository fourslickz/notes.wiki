```
su - zimbra
```


```
cd ~/jetty/webapps/zimbra/logos
zmprov md globaldataaksespersada.net.id zimbraSkinLogoURL https://mail.globaldataaksespersada.net.id
zmprov md globaldataaksespersada.net.id zimbraSkinLogoLoginBanner /logos/LoginBanner_white.png
zmprov md globaldataaksespersada.net.id zimbraSkinLogoAppBanner /logos/AppBanner_white.png
zmmailboxdctl restart
```