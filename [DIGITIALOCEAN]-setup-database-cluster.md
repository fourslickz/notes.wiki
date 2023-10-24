1. install do control panel
```
snap install doctl
```

***

2. generate token
```
https://cloud.digitalocean.com/account/api/tokens
```

***
3. initialize authentication
```
doctl auth init
```

***
4. preview database list (using cli)
```
doctl databases list
```

***

5. add user (cli)
```
doctl databases user create <database-id> <user-name> [flags]
```

***

6. revoke permission first
```
REVOKE ALL ON example_database FROM 'example_user'@'%';
```

***
7. grant permission
```
GRANT ALL ON example_database TO 'example_user'@'%';
```