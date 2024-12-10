```
SELECT 
    tm_data_anggota.id AS id,
    tm_data_anggota.nama AS nama,
    tm_data_sekolah.name AS sekolah
FROM 
    tm_data_anggota

INNER JOIN 
    tm_data_sekolah
ON 
    tm_data_anggota.sekolah_id = tm_data_sekolah.id
WHERE
    gol_pramuka_id = 379;
```