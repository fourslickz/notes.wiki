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
docker run --rm -it -d --name centos webdev_centos:Dockerfile
```