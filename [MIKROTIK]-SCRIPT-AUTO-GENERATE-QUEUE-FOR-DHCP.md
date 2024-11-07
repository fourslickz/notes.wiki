```
/ip dhcp-server set 0 lease-script="
:if (\$leaseBound = 1) do={
    /queue simple add name=\"queue_\$leaseActIP\" target=\$leaseActIP max-limit=2M/2M
} else={
    /queue simple remove [find name=\"queue_\$leaseActIP\"]
}"
```