```
redis-cli -a yourpassword -p 6379 --scan --pattern "place:cache:*" 

redis-cli -a yourpassword -p 6379 --scan --pattern "google_place_details:*" | xargs redis-cli -a yourpassword -p 6379 del
```