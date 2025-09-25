```bash
wget -O - 'https://repo.proxysql.com/ProxySQL/repo_pub_key' | apt-key add -

echo deb https://repo.proxysql.com/ProxySQL/proxysql-2.5.x/$(lsb_release -cs)/ ./ \
    | tee /etc/apt/sources.list.d/proxysql.list

apt update
apt install proxysql -y

mysql -u admin -padmin -h 127.0.0.1 -P6032
```