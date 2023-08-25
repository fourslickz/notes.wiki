```
SELECT name, count(name) FROM `db-name`.table_name group by name having count(name) > 1;
```