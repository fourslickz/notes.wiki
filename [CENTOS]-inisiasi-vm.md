## adduser user
```
adduser pramuka
passwd pramuka
```

## register group wheel
```
usermod -aG wheel pramuka
```

## generate ssh-key
```
su - pramuka
ssh-keygen -t rsa 
```

## copy authorized keys
```
sudo cp /root/.ssh/authorized_keys ~/.ssh/
```

## change ssh port 
```
semanage port -a -t ssh_port_t -p tcp 2244
semanage port -m -t ssh_port_t -p tcp 2244
```

## ssh config
```
Port 2244
PermitRootLogin no
PasswordAuthentication no
```

## set timezone Asia/Jakarta
```
timedatectl set-timezone Asia/Jakarta
```

## set hostname
```
timedatectl set-timezone Asia/Jakarta
```

