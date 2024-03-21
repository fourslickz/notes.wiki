```
#!/bin/bash

user=yourAdminUser
pass=yourAdminPass
host=localhost
port=27017

dump=/usr/bin/mongodump
dir=/root/backup_db/mongo

remote_dir=/home/pramuka/backup_db/mongo
remote_host=ipOfServer
remote_user=usernameOfServer
remote_ssh_port=sshPortOfServer

# backup function
backup(){
  echo "backup DB: $dbs [proceed]";
  date=$(date +%Y%m%d-%H%M%S)
  tanggal=$(date +%d)
  bulan=$(date +%m)
  tahun=$(date +%Y)

  if [ ! -d "$dir/$tahun/$bulan/$tanggal/" ];
    then mkdir --parents $dir/$tahun/$bulan/$tanggal;
  fi

  # dump
  $dump --forceTableScan --host $host --port $port -u $user -p $pass --authenticationDatabase $dbs --db $dbs --out $dir/$tahun/$bulan/$tanggal/$dbs-$date
  zip -rm $dir/$tahun/$bulan/$tanggal/$dbs-$date.zip $dir/$tahun/$bulan/$tanggal/$dbs-$date

  cd $dir
  rsync -avz -e "ssh -p 2244" --relative ./$tahun/$bulan/$tanggal/$dbs-$date.zip $remote_user@$remote_host:$remote_dir

  echo "done";
  echo "";
}

# backup process
database="db1 db2 db3"
for dbs in $database
do
  backup
done
```