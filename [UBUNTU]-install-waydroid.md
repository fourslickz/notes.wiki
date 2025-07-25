## setup
```
sudo apt update
sudo apt install curl ca-certificates -y
curl https://repo.waydro.id | sudo bash
sudo apt install waydroid -y
sudo waydroid init -s GAPPS -f
```

## run
```
waydroid session start
waydroid show-full-ui
```