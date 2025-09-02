## json array
```
jq -R -s -c 'split("\n")[:-1]' user_id_21_31_agustus.txt > user_id_21_31_agustus.json
```

## json object
```
jq -R -s '{user_ids: split("\n")[:-1]}' user_id_21_31_agustus.txt > user_id_21_31_agustus.json
```
