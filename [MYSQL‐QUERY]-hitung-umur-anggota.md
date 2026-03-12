```
SELECT 
    TIMESTAMPDIFF(YEAR, a.tanggal_lahir, CURDATE()) AS umur,
    COUNT(*) AS jumlah
FROM tm_data_anggota a
JOIN tm_data_sekolah s ON a.sekolah_id = s.id
JOIN tm_ref_kecamatan kec ON s.kecamatan_id = kec.id
JOIN tm_ref_kabupaten kab ON kec.kabupaten_id = kab.id
WHERE kab.propinsi_id = 71
AND a.tanggal_lahir >= DATE_SUB(CURDATE(), INTERVAL 71 YEAR)
AND a.tanggal_lahir < DATE_SUB(CURDATE(), INTERVAL 7 YEAR)

GROUP BY umur
ORDER BY umur;
```