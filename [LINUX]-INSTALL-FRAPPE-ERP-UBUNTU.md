## Install prerequisites
```
sudo apt update
sudo apt install -y python3-dev python3-setuptools python3-pip python3-venv git mariadb-client-core-10.6 redis-server wkhtmltopdf
```

## Install NodeJS & Yarn
```
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs
npm install --global yarn
```

## Install bench
```
pip3 install frappe-bench
bench init frappe-bench --frappe-branch version-15
cd frappe-bench
```

## Check DB Connection
```
mysql -h 10.130.249.233 -P 6033 -u frappeadmin -p
```