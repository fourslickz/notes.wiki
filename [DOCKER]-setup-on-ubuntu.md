```
apt install apt-transport-https ca-certificates curl software-properties-common
```

```
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

```
apt update
```

```
apt install docker-ce docker-ce-cli containerd.io docker-compose
```

```
docker rm $(docker ps -a -f status=exited -f status=created -q)
```

```
docker rmi $(docker images -q)
```

```
apt-get install pass gnupg2
```
