```
apt install grpcurl
```
```
grpcurl -plaintext localhost:50051 list
```

```
grpcurl -plaintext localhost:50051 list user.UserService
```

```
grpcurl -plaintext \
-d '{"id":1}' \
localhost:50051 \
user.UserService/FindOne
```