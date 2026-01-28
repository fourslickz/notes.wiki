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

## sync between bucket
```
aws s3 sync s3://tes/ayosiswa/ s3://ayo-satu-staging/ayosiswa/ \
  --endpoint-url https://sgp1.digitaloceanspaces.com \
  --profile rin_dev
```

## example
```
aws s3 cp revisi_pramuka_sample.xlsx s3://ayo-satu-staging/integrasi/docs/revisi_pramuka_sample.xlsx --profile rin_stg --endpoint-url https://sgp1.digitaloceanspaces.com --acl public-read
aws s3 cp revisi_pramuka_sample.xlsx s3://tes/integrasi/docs/revisi_pramuka_sample.xlsx --profile rin_dev --endpoint-url https://sgp1.digitaloceanspaces.com --acl public-read
aws s3 cp revisi_pramuka_sample.xlsx s3://ayosatu/integrasi/docs/revisi_pramuka_sample.xlsx --profile rin_prod --endpoint-url https://sgp1.digitaloceanspaces.com --acl public-read

prod: https://ayosatu.sgp1.digitaloceanspaces.com/integrasi/docs/revisi_pramuka_sample.xlsx
stg: https://ayo-satu-staging.sgp1.digitaloceanspaces.com/integrasi/docs/revisi_pramuka_sample.xlsx
tes: https://ayo-satu-staging.sgp1.digitaloceanspaces.com/integrasi/docs/revisi_pramuka_sample.xlsx
```