```
#!/bin/bash

user=yourAdminUser
pass=yourAdminPass
host=localhost
port=27017

dump=/usr/bin/mongodump
dir=/root/backup_db

remote_dir=/home/user/backup_db/mongo/
remote_host=ipOfServer
remote_user=usernameOfServer
remote_ssh_port=sshPortOfServer

# backup function
backup(){
  echo "backup DB: $dbs [proceed]";

  date=$(date +%Y%m%d-%H%M)

  # dump
  $dump --forceTableScan --host $host --port $port -u $user -p $pass --authenticationDatabase admin --db $dbs --out $dir
  zip -rm $dir/$dbs-$date.zip $dir/$dbs

  # send to archive server
  scp -P $remote_ssh_port $dir/$dbs-$date.zip $remote_user@$remote_host:$remote_dir

  echo "done";
  echo "";
}

# backup process
database="db1 db2"
for dbs in $database
do
  backup
done


# remove old file
find $dir -type f -mtime +7 -delete
```