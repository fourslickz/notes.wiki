## check semua snap
```
snap list --all
```

## Remove snap yang sudah tidak digunakan
```
snap list --all | awk '/disabled/{print $1}' | sort -u | while read snap; do
  snap remove --purge "$snap"
done
```

## Set Maksimal 2 revision
```
snap set system refresh.retain=2
```
