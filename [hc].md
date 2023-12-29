```
Flags: I - invalid 
 0   name="GAME-INDIHOME-BROWSING-GLOBALEXTREME" owner="admin" policy=ftp,reboot,read,write,policy,test,password,sniff,sensitive dont-require-permissions=no run-count=0 source=
       / ip route disable [find where active static];
       /ip route enable [find comment=GAME-INDIHOME];
       /ip route enable [find comment=BROWSING-GLOBALEXTREME];

 1   name="GAME-GLOBALEXTREME-BROWSING-INDIHOME" owner="admin" policy=ftp,reboot,read,write,policy,test,password,sniff,sensitive dont-require-permissions=no run-count=0 source=
       / ip route disable [find where active static];
       /ip route enable [find comment=GAME-GLOBALEXTREME];
       /ip route enable [find comment=BROWSING-INDIHOME];

 2   name="FULL-GLOBALEXTREME" owner="admin" policy=ftp,reboot,read,write,policy,test,password,sniff,sensitive dont-require-permissions=no run-count=0 source=
       / ip route disable [find where active static];
       /ip route enable [find comment=GAME-GLOBALEXTREME];

 3   name="FULL-INDIHOME" owner="admin" policy=ftp,reboot,read,write,policy,test,password,sniff,sensitive dont-require-permissions=no run-count=0 source=
       / ip route disable [find where active static];
       /ip route enable [find comment=GAME-INDIHOME];

 4   name="generate-mangle-and-queue-browsing" owner="admin" policy=ftp,reboot,read,write,policy,test,password,sniff,sensitive dont-require-permissions=no run-count=0 source=
       # ROUTE-BROWSING
       / ip firewall mangle
       add chain=prerouting action=mark-routing new-routing-mark=ROUTE-BROWSING passthrough=no protocol=tcp src-address-list=LAN dst-address-list=!LOCAL-NET dst-port=80,443,8080
       add chain=prerouting action=mark-routing new-routing-mark=ROUTE-BROWSING passthrough=no protocol=udp src-address-list=LAN dst-address-list=!LOCAL-NET dst-port=80,443,8080
       
       # QUEUE TREE PARENT
       /queue tree add name="ALL" parent=global
       
       :for b from 1  to 9 do={
              / ip firewall mangle add chain=forward action=mark-connection new-connection-mark="conn-browsing-0$b" passthrough=yes protocol=tcp src-address="192.168.1.$b" dst-address-list=!LOCAL-NET dst-port=80,443
              / ip firewall mangle add chain=forward action=mark-connection new-connection-mark="conn-browsing-0$b" passthrough=yes protocol=udp src-address="192.168.1.$b" dst-address-list=!LOCAL-NET dst-port=80,443
              / ip firewall mangle add chain=forward action=mark-packet new-packet-mark="packet-browsing-0$b" passthrough=no connection-mark="conn-browsing-0$b"\t
       
             / queue tree add name="pc-0$b" parent=ALL packet-mark="packet-browsing-0$b" limit-at=0 queue=default-small priority=8 max-limit=10M burst-limit=0 burst-threshold=0 burst-time=0s
       }
       
       :for c from 10  to 26 do={
              / ip firewall mangle add chain=forward action=mark-connection new-connection-mark="conn-browsing-$c" passthrough=yes protocol=tcp src-address="192.168.1.$c" dst-address-list=!LOCAL-NET dst-port=80,443
              / ip firewall mangle add chain=forward action=mark-connection new-connection-mark="conn-browsing-$c" passthrough=yes protocol=udp src-address="192.168.1.$c" dst-address-list=!LOCAL-NET dst-port=80,443
              / ip firewall mangle add chain=forward action=mark-packet new-packet-mark="packet-browsing-$c" passthrough=no connection-mark="conn-browsing-$c"\t
       
             / queue tree add name="pc-$c" parent=ALL packet-mark="packet-browsing-$c" limit-at=0 queue=default-small priority=8 max-limit=10M burst-limit=0 burst-threshold=0 burst-time=0s
       }
       
       :for d from 27  to 44 do={
              / ip firewall mangle add chain=forward action=mark-connection new-connection-mark="conn-browsing-$d" passthrough=yes protocol=tcp src-address="192.168.1.$d" dst-address-list=!LOCAL-NET dst-port=80,443
              / ip firewall mangle add chain=forward action=mark-connection new-connection-mark="conn-browsing-$d" passthrough=yes protocol=udp src-address="192.168.1.$d" dst-address-list=!LOCAL-NET dst-port=80,443
              / ip firewall mangle add chain=forward action=mark-packet new-packet-mark="packet-browsing-$d" passthrough=no connection-mark="conn-browsing-$d"\t
       
             / queue tree add name="pc-$d" parent=ALL packet-mark="packet-browsing-$d" limit-at=0 queue=default-small priority=8 max-limit=10M burst-limit=0 burst-threshold=0 burst-time=0s
       }
       
       :for e from 45  to 56 do={
              / ip firewall mangle add chain=forward action=mark-connection new-connection-mark="conn-browsing-$e" passthrough=yes protocol=tcp src-address="192.168.1.$e" dst-address-list=!LOCAL-NET dst-port=80,443
              / ip firewall mangle add chain=forward action=mark-connection new-connection-mark="conn-browsing-$e" passthrough=yes protocol=udp src-address="192.168.1.$e" dst-address-list=!LOCAL-NET dst-port=80,443
              / ip firewall mangle add chain=forward action=mark-packet new-packet-mark="packet-browsing-$e" passthrough=no connection-mark="conn-browsing-$e"\t
       
              / queue tree add name="pc-$e" parent=ALL packet-mark="packet-browsing-$e" limit-at=0 queue=default-small priority=8 max-limit=30M burst-limit=0 burst-threshold=0 burst-time=0s
       }
       

 5   name="client[GLOBALEXTREME]_server-game[INDIHOME]" owner="four" policy=ftp,reboot,read,write,policy,test,password,sniff,sensitive,romon dont-require-permissions=no run-count=0 source=
       / ip route disable [find where active static];
       / ip route enable [find comment=GAME-GLOBALEXTREME];
       / ip route enable [find comment=SERVER-GAME-INDIHOME];


```