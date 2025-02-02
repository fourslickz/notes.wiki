```
[root@staging ~]# usermod -aG docker zabbix
[root@staging ~]# sudo -u zabbix docker info
[root@staging ~]# systemctl restart zabbix-agent2
```