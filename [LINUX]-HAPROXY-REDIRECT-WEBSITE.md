## EDIT CONFIG
nano /etc/haproxy/haproxy.cfg
```
global
    log /dev/log local0
    maxconn 50000
    daemon

defaults
    log     global
    mode    tcp
    option  tcplog
    timeout connect 5s
    timeout client  1m
    timeout server  1m

frontend ft_https
    bind *:443
    mode tcp

    tcp-request inspect-delay 5s
    tcp-request content accept if { req_ssl_hello_type 1 }

    use_backend be_integrasi_dev if { req_ssl_sni -i integrasi.ayosatu.id }
    default_backend be_integrasi_dev

backend be_integrasi_dev
    mode tcp
    server integrasi_srv 178.128.106.59:443 check
```