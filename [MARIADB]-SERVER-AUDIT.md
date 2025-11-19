## 1. setup plugin 
```
INSTALL SONAME 'server_audit';
```
## 2. cek plugin
```
SELECT * FROM information_schema.PLUGINS WHERE PLUGIN_NAME='server_audit';
```
## 3. cek variable
```
SHOW GLOBAL VARIABLES LIKE 'server_audit%';
```