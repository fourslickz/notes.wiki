## INSTALL PACKAGE SWAKS
```
apt install swaks
```
## SCRIPTS
```
#!/bin/bash
SMTP_SERVER="mail.alx.xyz"
SMTP_PORT=587
SMTP_USER="info@alx.xyz"
SMTP_PASS="your-password"
TO_EMAIL="admin@gmail.com"

swaks --to "$TO_EMAIL" \
      --from "$SMTP_USER" \
      --server "$SMTP_SERVER" \
      --port "$SMTP_PORT" \
      --auth LOGIN \
      --auth-user "$SMTP_USER" \
      --auth-password "$SMTP_PASS" \
      --tls \
      --header "Subject: Test SMTP dari bash" \
      --body "Email test dari bash script sukses terkirim ✅"
```
