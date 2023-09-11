**my.cnf**
```
[mysqld]
interactive_timeout=180
wait_timeout=180
```

**mysql console**
```
SET GLOBAL interactive_timeout = 180;
SET GLOBAL wait_timeout = 180;
```