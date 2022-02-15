```    
:for e from 1 to 253 do={
       /queue simple add name="PC-$e" target="192.168.0.$e" max-limit=5000000/5000000 limit-at=5000000/5000000 parent=LAN
}
```