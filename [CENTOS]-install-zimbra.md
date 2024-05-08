```
setenforce 0
```
**vim /etc/hosts**
```
<ip-address> <FQDN> <name>
192.168.1.20 mail.example.id mail
```

```
yum install wget
wget https://files.zimbra.com/downloads/8.8.15_GA/zcs-8.8.15_GA_3869.RHEL7_64.20190918004220.tgz
tar -xzvf zcs-8.8.15_GA_3869.RHEL7_64.20190918004220.tgz
cd zcs-8.8.15_GA_3953.RHEL8_64.20200629025823
./install.sh
```

```
su zimbra - 
zmcontrol status
```

**Zimbra Admin**
```
https://ip-address:7071/
```

**Zimbra Webmail**
```
https://ip-address
```

```
https://mtarget.co/blog/apa-itu-error-smtp-550-dan-bagaimana-cara-memperbaikinya/
```