```
[Frappe Server]
     │
     ▼
[ProxySQL]
     │
 ┌───────────────┬───────────────┐
 ▼               ▼               ▼
[Node-1]       [Node-2]       [Node-3]
 (WRITE)        (READ)         (READ)
```
## INSTALL
```
apt install -y wget lsb-release ca-certificates apt-transport-https
wget -O - https://repo.proxysql.com/ProxySQL/proxysql-3.0.x/repo_pub_key | sudo apt-key add -
echo "deb https://repo.proxysql.com/ProxySQL/proxysql-3.0.x/$(lsb_release -sc)/ ./" | sudo tee /etc/apt/sources.list.d/proxysql.list
apt update
apt install proxysql mariadb-client
systemctl enable proxysql
systemctl start proxysql
systemctl status proxysql
```

## LOGIN INTO PROXYSQL CONSOLE
```
mysql -u admin -padmin -h 127.0.0.1 -P6032
```

## CHECK host on the table mysql_servers
```
MySQL [(none)]> select * from mysql_servers;
Empty set (0.000 sec)

MySQL [(none)]>
``
