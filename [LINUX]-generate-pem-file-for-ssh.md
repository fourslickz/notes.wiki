```
ssh-keygen -t rsa -b 4096 -m PEM
cat ~/.ssh/id_rsa.pub > ~/.ssh/authorized_keys
openssl rsa -in ~/.ssh/id_rsa -outform pem > ~/public.pem
chmod 600 public.pem
ssh -i ~/public.pem user@localhost
```