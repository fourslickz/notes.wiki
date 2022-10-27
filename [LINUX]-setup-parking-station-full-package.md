```
ACTION=="add", SUBSYSTEMS=="usb", ATTRS{idVendor}=="04b8", ATTRS{idProduct}=="0202", SYMLINK+="printer0", MODE="0777"
ACTION=="add", SUBSYSTEMS=="usb", ATTRS{idVendor}=="067b", ATTRS{idProduct}=="2303", SYMLINK+="gate0", MODE="0777"
```

***

```
apt -y install lsb-release apt-transport-https ca-certificates net-tools wget curl git python3-pip gunicorn 
```

***

```
pip3 install pyserial python-escpos flask flask_cors evdev requests websocket-server opencv-python 
```

***

```
curl -sL https://deb.nodesource.com/setup_16.x -o nodesource_setup.sh
bash nodesource_setup.sh
apt-get install -y nodejs
apt-get install -y build-essential
```