```
apt-get install mongodb
```

```
wget -qO - https://www.mongodb.org/static/pgp/server-6.0.asc | apt-key add -
apt-get install gnupg
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/6.0 multiverse" | tee /etc/apt/sources.list.d/mongodb-org-6.0.list
apt-get install -y mongodb-mongosh
```

```
mongosh "mongodb://localhost:27017"
--




```
sudo mongoimport --db newdb --collection restaurants --file primer-dataset.json
```

```
composer require jenssegers/mongodb
```

