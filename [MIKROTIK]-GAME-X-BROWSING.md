```
/routing table
add name=to-isp-game fib
add name=to-isp-browsing fib

---
/ip route
# Default routes untuk masing-masing table
add dst-address=0.0.0.0/0 gateway=1.1.1.1 routing-table=to-isp-game
add dst-address=0.0.0.0/0 gateway=2.2.2.2 routing-table=to-isp-browsing

# Route ke DNS ISP1 via ISP1
add dst-address=203.130.196.6 gateway=1.1.1.1 routing-table=to-isp-game

# Route ke DNS ISP2 via ISP2
add dst-address=180.131.144.144 gateway=2.2.2.2 routing-table=to-isp-browsing

---

/ip firewall mangle
add chain=prerouting protocol=tcp dst-port=80,443 in-interface=bridge-lan action=mark-connection new-connection-mark=conn_browsing passthrough=yes

/ip firewall mangle
add chain=prerouting connection-mark=conn_browsing in-interface=bridge-lan action=mark-routing new-routing-mark=to-isp-browsing passthrough=yes

/ip firewall mangle
add chain=prerouting connection-mark=!conn_browsing in-interface=bridge-lan action=mark-routing new-routing-mark=to-isp-game passthrough=yes

---

/ip firewall mangle
add chain=prerouting protocol=udp dst-port=53 in-interface=bridge-lan connection-mark=!conn_browsing action=mark-routing new-routing-mark=to-isp-game passthrough=yes
add chain=prerouting protocol=udp dst-port=53 in-interface=bridge-lan connection-mark=conn_browsing action=mark-routing new-routing-mark=to-isp-browsing passthrough=yes

---
/ip firewall nat
add chain=dstnat protocol=udp dst-port=53 in-interface=bridge-lan action=redirect to-ports=53

---
/ip dns
set servers=203.130.196.6,180.131.144.144 allow-remote-requests=yes

```