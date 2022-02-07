
**install :**
```
apt-get install ntp
```


**aktif pada start:**
```
systemctl enable ntp
```

**check version:**
```
sntp --version
```

**edit configuration**
```
nano /etc/ntp.conf
```

server utama yang di gunakan sebagai referensi
```
server 0.us.pool.ntp.org
server 1.us.pool.ntp.org
server 2.us.pool.ntp.org
server 3.us.pool.ntp.org

broadcast 192.168.100.0/24
broadcastclient
```

**restart service ntp**
```
service ntp restart
```

**install package untuk cek ntp server**
```
apt-get install ntpdate
```

**sinkronisasi dengan ntp-server**
```
ntpdate ip-server-ntp
```