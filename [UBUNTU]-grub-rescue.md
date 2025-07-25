## check partitiion with boot folder
```
ls
```
## set grub
```
set root=(hd0,msdos6)
set prefix=(hd0,msdos6)/boot/grub
insmod normal
normal
```
## after normal boot, reinstall grub
```
sudo update-grub
sudo grub-install /dev/sda
```