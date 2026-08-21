## ARCHIVE
```
tar -czf backup.tar.gz /path/to/folder
gpg -c backup.tar.gz
```

## EXTRACT
```
gpg -d backup.tar.gz.gpg > backup.tar.gz
tar -xzf backup.tar.gz
```
