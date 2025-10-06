```
[Frappe Server]
     │
     ▼
[ProxySQL]
     │
 ┌───────────────┬───────────────┐
 ▼               ▼               ▼
[Node-1]       [Node-2]       [Node-3]
 (WRITE)        (READ)         (READ)
```