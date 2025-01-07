```
cd /usr/local/src/
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip 
clear
./aws/install 
aws --version
aws configure
```

***
```
aws s3 cp s3://bucket-name/directory/sub-directory ./ --recursive --endpoint-url=https://sgp1.digitaloceanspaces.com
```

***
```
aws s3api head-object --bucket bucket-name --key directory/sub-directory/sub-directory/filename --endpoint-url https://sgp1.digitaloceanspaces.com
```