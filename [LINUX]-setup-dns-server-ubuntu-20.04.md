    1  ps ax
    2  nano /etc/resolv.conf 
    3  nano /etc/NetworkManager/dispatcher.d/hook-network-manager 
    4  ls -lah /etc/resolv.conf 
    5  rm -f /etc/resolv.conf 
    6  systemctl disable systemd-resolved
    7  nano /etc/resolv.conf
    8  apt-get update
    9  apt-get install bind9
   10  apt-get install bind9-utils 
   11  cd /etc/bind/
   12  ls
   13  nano named.conf
   14  nano named.conf.local 
   15  nano named.conf
   16  nano named.conf.local 
   17  nano /etc/bind/best.net.id.db
   18  apt-get install mc
   19  mcedit /etc/bind/best.net.id.db
   20  nano /etc/bind/best.net.id.db
   21  nano /etc/bind/named.conf.local 
   22  nano /etc/bind//etc/bind/103.77.156-ip.db
   23  nano /etc/bind/103.77.156-ip.db
   24  cd /etc/bin
   25  cd /etc/bind/
   26  ls
   27  named-checkzone best.net.id /etc/bind/best.net.id.db 
   28  nano /etc/bind/best.net.id.db
   29  named-checkzone best.net.id /etc/bind/best.net.id.db 
   30  named-checkzone 0.156.77.103.in-addr.arpa /etc/bind/103.77.156-ip.db 
   31  rndc reload
   32  dig mail.best.net.id @103.77.156.150
   33  nano /etc/resolv.conf 
   34  dig mail.best.net.id @103.77.156.150
   35  systemctl start bind9
   36  systemctl enable bind9
   37  systemctl enable bind9.service
   38  cd /etc/systemd/system/
   39  ls
   40  more bind9.service 
   41  systemctl status bind9
   42  dig mail.best.net.id @103.77.156.150
   43  dig best.net.id
   44  dig ns1.best.net.id
   45  host -t mx best.net.id
   46  clear
   47  ps axu
   48  systemctl enable bind9
   49  systemctl enable named
   50  reboot
   51  apt install net-tools
   52  netstat -pln
   53  ping ns2.best.net.id
   54  ping 103.77.156.126
   55  history