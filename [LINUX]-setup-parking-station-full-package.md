```
ACTION=="add", SUBSYSTEMS=="usb", ATTRS{idVendor}=="04b8", ATTRS{idProduct}=="0202", SYMLINK+="printer0", MODE="0777"
ACTION=="add", SUBSYSTEMS=="usb", ATTRS{idVendor}=="067b", ATTRS{idProduct}=="2303", SYMLINK+="gate0", MODE="0777"
```

***

```
apt -y install lsb-release apt-transport-https ca-certificates ssh net-tools wget curl git python3-pip gunicorn supervisor
```

***

```
pip3 install pyserial python-escpos flask flask_cors evdev requests websocket-server opencv-python 
```

***

```
curl -sL https://deb.nodesource.com/setup_16.x -o nodesource_setup.sh
bash nodesource_setup.sh
apt-get install -y nodejs build-essential
```

***

```
nano /etc/netplan/01-network-manager-all.yaml
```

```
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    enp2s0:
      dhcp4: no
      addresses: [192.168.10.106/24]
      gateway4: 192.168.10.254
      nameservers:
       addresses: [1.1.1.1,8.8.8.8]
```