## Install prerequisites
```
sudo apt update
sudo apt install -y python3-dev python3-setuptools python3-pip python3-venv git mariadb-client-core-10.6 redis-server wkhtmltopdf
```

## Install NodeJS & Yarn
```
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs
sudo npm install --global yarn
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

## Initialize project
```
bench new-site erp-dbesto-be.ayosatu.my.id \
  --db-host 10.130.249.233 \
  --db-port 6033 \
  --db-root-username frappeadmin \
  --db-root-password your-password-db \
  --admin-password frappeAdmin

bench get-app erpnext --branch version-15
bench --site erp-dbesto-be.ayosatu.my.id install-app erpnext
bench get-app git@github.com:IT-RIN-AYOSATU/ERP-DBESTO-FINANCE-APP.git --branch staging
bench --site erp-dbesto-be.ayosatu.my.id install-app ebmapp
bench --site erp-dbesto-be.ayosatu.my.id migrate
```

## Upgrade Python requirements
```
source env/bin/activate
pip3 install -r ./apps/ebmapp/ebmapp/requirements.txt
```

## Configure sites
```
nano sites/erp-dbesto-be.ayosatu.my.id/site_config.json
```
```
{
 "db_name": "_881bf8e88aff5e17",
 "db_password": "UPsLZFJKCHUrDWQI",
 "db_type": "mariadb",
 "allow_cors": ["http://localhost:5173", "https://fe-dbesto.ayosatu.my.id"]
}
```

## Optional Setup
```
bench start
bench setup nginx
bench setup supervisor

bench --site all clear-cache
bench --site all migrate
```

## Install wkhtmltopdf
```
sudo apt update
sudo apt install -y \
  fontconfig \
  libfreetype6 \
  libjpeg-turbo8 \
  libpng16-16 \
  libxrender1 \
  libxext6 \
  xfonts-75dpi \
  xfonts-base
```

```
cd /tmp
wget https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-2/wkhtmltox_0.12.6.1-2.jammy_amd64.deb
sudo dpkg -i wkhtmltox_0.12.6.1-2.jammy_amd64.deb
```