ACTION=="add", SUBSYSTEMS=="usb", ATTRS{idVendor}=="04b8", ATTRS{idProduct}=="0202", SYMLINK+="printer0", MODE="0777"
ACTION=="add", SUBSYSTEMS=="usb", ATTRS{idVendor}=="067b", ATTRS{idProduct}=="2303", SYMLINK+="gate0", MODE="0777"


apt-get install python3-pip

pip3 install gunicorn
pip3 install pyserial
pip3 install python-escpos
pip3 install flask flask_cors
pip3 install evdev
pip3 install requests
pip3 install websocket-server
pip3 install opencv-python