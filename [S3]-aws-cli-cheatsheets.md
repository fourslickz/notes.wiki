## lihat isi bucket
```
aws s3 ls s3://ayo-satu-staging  --profile rin_stg  --endpoint-url https://sgp1.digitaloceanspaces.com
```

```
aws s3 ls s3://ayo-satu-staging/yourpacker/  --profile rin_stg  --endpoint-url https://sgp1.digitaloceanspaces.com
```
## upload file
```
aws s3 cp file.zip s3://ayo-satu-staging/file.zip \
  --profile rin_stg \
  --endpoint-url https://sgp1.digitaloceanspaces.com
```

## download file
```
aws s3 cp s3://ayo-satu-staging/db.sql ./db.sql \
  --profile rin_stg \
  --endpoint-url https://sgp1.digitaloceanspaces.com
```

## sync directory
```
aws s3 sync ./logs s3://ayo-satu-staging \
  --profile rin_stg \
  --endpoint-url https://sgp1.digitaloceanspaces.com
```