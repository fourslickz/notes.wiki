```
/interface ethernet
set [ find default-name=ether1 ] name=ether1-speedy
set [ find default-name=ether2 ] name=ether2-biznet
set [ find default-name=ether3 ] name=ether3-lan
```
***
setup ip address router
```
/ip address
add address=192.168.1.254/24 interface=ether1-speedy network=192.168.1.0
add address=192.168.18.254/24 interface=ether2-biznet network=192.168.18.0
add address=192.168.0.254/24 interface=ether3-lan network=192.168.0.0
```
***
setup ip firewall nat
```
/ip firewall nat
add action=masquerade chain=srcnat comment=NAT-LAN src-address=192.168.0.0/24
```
***
setup ip firewall mangle
```
***
/ip firewall mangle port 80, 443
```
add action=mark-routing chain=prerouting comment=route-browsing dst-port=\
    80,443 in-interface=ether9-lan new-routing-mark=route-browsing \
    passthrough=no protocol=tcp src-address=192.168.0.0/24
add action=mark-routing chain=prerouting comment=route-browsing dst-port=\
    80,443 in-interface=ether9-lan new-routing-mark=route-browsing \
    passthrough=no protocol=udp src-address=192.168.0.0/24
```