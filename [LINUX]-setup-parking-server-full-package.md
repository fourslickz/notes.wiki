```
nano /etc/netplan/00-installer-config.yaml
```

```
network:
    ethernets:
        enp0s3:
            addresses:
                - 192.168.10.1/24
            dhcp4: false
            routes:
                - to: default
                  via: 192.168.10.254
            nameservers:
                addresses:
                 - 8.8.8.8
                 - 8.8.4.4
```