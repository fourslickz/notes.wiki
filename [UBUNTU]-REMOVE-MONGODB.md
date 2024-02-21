**1. Remove partially installed packages of mongodb-org**

```
sudo apt-get purge mongodb-org*
```

**2. Remove existing mongodb package**

```
sudo apt remove mongodb
sudo apt purge mongodb
sudo apt autoremove
```

**3. Re-Install mongodb-org**
```
sudo apt-get install -y mongodb-org
```