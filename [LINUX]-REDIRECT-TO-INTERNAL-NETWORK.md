```
iptables -t nat -A PREROUTING -i ens3 -p tcp --dport 82 -j DNAT --to-destination 10.8.0.6:8088
iptables -A FORWARD -p tcp -d 10.8.0.6 --dport 8088 -m state --state NEW,ESTABLISHED,RELATED -j ACCEPT
iptables -t nat -A POSTROUTING -d 10.8.0.6 -p tcp --dport 8088 -j MASQUERADE
```