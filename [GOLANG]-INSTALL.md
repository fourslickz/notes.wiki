```
wget https://go.dev/dl/go1.23.3.linux-amd64.tar.gz
```

```
tar -C /usr/local -xzf go1.23.3.linux-amd64.tar.gz
```

```
echo "export PATH=\$PATH:/usr/local/go/bin" >> ~/.bashrc
```

```
source ~/.bashrc
```

```
go version
```