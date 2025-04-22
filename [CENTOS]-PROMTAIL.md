```
  223  cd /opt/promtail/
  224  wget https://github.com/grafana/loki/releases/latest/download/promtail-linux-amd64 -O promtail
  225  wget https://github.com/grafana/loki/releases/download/v3.3.2/promtail-linux-amd64.zip
  227  rm -f promtail
  228  unzip promtail-linux-amd64.zip
  230  ./promtail-linux-amd64
  234  ./promtail-linux-amd64 ==config.file /opt/promtail/config.yml
  245  mkdir /var/lib/promtail
  246  ./promtail-linux-amd64 --config.file config.yml
  257  cd /opt/promtail/
  269  cd /opt/promtail/
  270  ls /var/lib/promtail/
  272  nano /etc/systemd/system/promtail.service
  273  systemctl enable promtail
  274  systemctl start promtail
  275  systemctl status promtail
```