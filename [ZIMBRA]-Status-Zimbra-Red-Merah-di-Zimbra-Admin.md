```
/opt/zimbra/libexec/zmsyslogsetup
```

```
su - zimbra
/opt/zimbra/bin/zmsshkeygen
/opt/zimbra/bin/zmupdateauthkeys 
```

```
systemctl restart rsyslog
```

```
systemctl status crond
```


```
su - zimbra
/opt/zimbra/libexec/zmloggerinit
```

```
su - zimbra
zmcontrol restart
```

```
su - zimbra -c "/opt/zimbra/libexec/zmstatuslog"
```