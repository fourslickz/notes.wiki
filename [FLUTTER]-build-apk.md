create **key.properties**
```
storePassword=passwordapp
keyPassword=passwordapp
keyAlias=upload
storeFile=/home/username/upload-keystore.jks
```
**build for production mode**
```
flutter build apk --release --split-per-abi
```

**build for sandbox mode**
```
flutter build apk --release --split-per-abi --dart-define=SANDBOX=TRUE
```