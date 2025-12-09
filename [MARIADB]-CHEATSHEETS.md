## KILL QUERY TB_SERVICE
```
SELECT CONCAT('KILL ', ID, ';') AS kill_cmd
FROM information_schema.PROCESSLIST
WHERE INFO LIKE '%tb_service%';
```