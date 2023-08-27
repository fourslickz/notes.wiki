```
mkdir CENTOS
cd CENTOS/
touch Dockerfile
nano Dockerfile
```

```
docker build -t "webdev_centos:Dockerfile" .
```
```
docker run -p 80:80 --rm -it -d --name centos webdev_centos:Dockerfile
```

```
docker exec -it bb8e3a8286da bash
```
