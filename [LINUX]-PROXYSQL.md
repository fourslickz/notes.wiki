## Install proxysql
```bash
wget -O - 'https://repo.proxysql.com/ProxySQL/repo_pub_key' | apt-key add -

echo deb https://repo.proxysql.com/ProxySQL/proxysql-2.5.x/$(lsb_release -cs)/ ./ \
    | tee /etc/apt/sources.list.d/proxysql.list

apt update
apt install proxysql -y

mysql -u admin -padmin -h 127.0.0.1 -P6032
```

## Tambahkan node Galera ke ProxySQL 
```bash
-- Writer group (10)
INSERT INTO mysql_servers (hostgroup_id, hostname, port, max_connections) 
VALUES (10, '10.0.0.11', 3306, 200);

-- Reader group (20)
INSERT INTO mysql_servers (hostgroup_id, hostname, port, max_connections) 
VALUES (20, '10.0.0.12', 3306, 200);
INSERT INTO mysql_servers (hostgroup_id, hostname, port, max_connections) 
VALUES (20, '10.0.0.13', 3306, 200);
```