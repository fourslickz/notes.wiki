**change to root user first**
```
sudo su -
```
***

**download gpg**
```
wget -qO - https://keys.anydesk.com/repos/DEB-GPG-KEY | apt-key add -
```
***

**create anydesk sources**
```
echo "deb http://deb.anydesk.com/ all main" > /etc/apt/sources.list.d/anydesk-stable.list
```
***

**update repository**
```
apt update
```
***

**install anydesk**
```
apt install anydesk
```
***

**logout from root user**
```
logout
```
***

**run anydesk**
```
anydesk
```
***

**maintainance**
```
anydesk --get-id
anydesk 'somepassword' | anydesk --set-password
```
***