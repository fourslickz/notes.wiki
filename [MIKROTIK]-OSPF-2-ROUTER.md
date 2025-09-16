## ROUTER 1
```
/routing ospf instance
set [ find default=yes ] router-id=172.16.0.1
/routing ospf area
add name=backbone area-id=0.0.0.0 instance=default
/routing ospf network
add network=192.168.100.0/24 area=backbone
```
## ROUTER-2
```
/routing ospf instance
set [ find default=yes ] router-id=172.16.0.2
/routing ospf area
add name=backbone area-id=0.0.0.0 instance=default
/routing ospf network
add network=192.168.110.0/24 area=backbone
add network=192.168.120.0/24 area=backbone
```
