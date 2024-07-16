```
kill $(ps aux | grep your_process_name | grep -v grep | awk '{print $2}')
```