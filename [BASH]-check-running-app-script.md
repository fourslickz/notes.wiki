```
#!/bin/bash
ps_out=`ps -ef | grep $1 | grep -v 'grep' | grep -v $0`
result=$(echo $ps_out | grep "$1")
if [[ "$result" != "" ]];then
    echo "Running"
else
    echo "Not Running"
    nohup /usr/bin/python3 /var/www/html/client/services/card_reader_rfid/card_read_rfid_app.py &
fi
```