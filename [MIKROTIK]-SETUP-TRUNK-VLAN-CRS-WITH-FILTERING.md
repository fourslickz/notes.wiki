```
/interface vlan
add interface=bridge name=vlan1 vlan-id=1
add interface=bridge name=vlan101 vlan-id=101
add interface=bridge name=vlan102 vlan-id=102

/interface bridge
add name=bridge vlan-filtering=yes

/interface bridge port
add bridge=bridge interface=ether1
add bridge=bridge interface=ether2
add bridge=bridge interface=ether24 //trunking

/interface bridge vlan
add bridge=bridge tagged=ether24 untagged=ether1 vlan-ids=101
add bridge=bridge tagged=ether24 untagged=ether2 vlan-ids=102
```