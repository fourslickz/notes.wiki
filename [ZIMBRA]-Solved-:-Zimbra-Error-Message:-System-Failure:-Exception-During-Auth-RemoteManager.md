```
zmprov ms mail.excellent.co.id zimbraRemoteManagementPort 10212
```
```
service sshd restart
```

***
```
cd /opt/zimbra/bin/
./zmsshkeygen
./zmupdateauthkeys
```
```
ssh -vi .ssh/zimbra_identity -o strictHostKeyChecking=no imbra@mail.excellent.co.id -p 10212
```

***
```
su - zimbra
zmcontrol status
```