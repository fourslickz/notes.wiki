**Step 1: Create a Bridge**
```
/interface vlan
add interface=bridge1 name=vlan-101 vlan-id=101
```
**Step 2: Add Ports to the Bridge**
```
/interface bridge vlan
add bridge=bridge tagged=ether1 untagged=ether2,ether3,ether4,ether5,ether6,ether7,ether9,ether10 vlan-ids=101
```

**Step 3: Define VLANs**
```
/interface bridge port
set [find interface=ether2] pvid=101
set [find interface=ether3] pvid=101
set [find interface=ether4] pvid=101
set [find interface=ether5] pvid=101
set [find interface=ether6] pvid=101
set [find interface=ether7] pvid=101
set [find interface=ether9] pvid=101
set [find interface=ether10] pvid=101
```
**Step 4: Assign VLANs to Ports**
```
/interface bridge
set bridge vlan-filtering=yes
```
**Step 5: Set PVIDs for Access Ports**
```
/ip address
add address= interface=vlan-101
```

**Step 6: Enable VLAN Filtering**
```
/interface bridge
set bridge vlan-filtering=yes
```