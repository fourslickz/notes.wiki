**MYSQL**
```
DELETE FROM `transaksi` WHERE date(tanggal_jam) = '2022-05-04' AND rand() < 0.3 
```