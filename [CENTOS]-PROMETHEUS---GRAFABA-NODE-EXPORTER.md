## NODE EXPORTER
```
wget https://github.com/prometheus/node_exporter/releases/download/v1.8.0/node_exporter-1.8.0.linux-amd64.tar.gz
tar zxvf node_exporter-1.8.0.linux-amd64.tar.gz
Mv node_exporter-1.8.0.linux-amd64/node_exporter /usr/local/bin/
```

```
nano /etc/systemd/system/node_exporter.service
```

```
# /etc/systemd/system/node_exporter.service
[Unit]
Description=Prometheus Node Exporter
After=network.target

[Service]
User=nobody
ExecStart=/usr/local/bin/node_exporter --web.listen-address=10.130.249.227:9100

[Install]
WantedBy=default.target

```

```
systemctl enable node_exporter
systemctl start node_exporter
systemctl status node_exporter
```