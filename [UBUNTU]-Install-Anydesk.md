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

**maintenance**

```
echo -e "ad.security.allow_logon_token=true\nad.features.unattended=true" >> ~/.anydesk/user.conf
sudo echo [your-custom-password] | anydesk --set-password
sudo sed -i '' -e 's/#  AutomaticLogin/AutomaticLogin/g' -e 's/#WaylandEnable/WaylandEnable/g' /etc/gdm3/custom.conf
sudo reboot
anydesk --get-status.
anydesk --get-id.

```
***