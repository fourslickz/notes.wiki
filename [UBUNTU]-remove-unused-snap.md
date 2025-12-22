## check semua snap
```
snap list --all
```

## Remove snap yang sudah tidak digunakan
```
snap list --all | awk '/disabled/{print $1, $3}' | while read snap rev; do
  snap remove "$snap" --revision="$rev"
done
```

## Set Maksimal 2 revision
```
snap set system refresh.retain=2
```
