## USER GROWTH 
```
use Carbon\Carbon;
$total = Profile::where('created_at', '>=', Carbon::now()->subDays(7))->count();
```

## DAU
```
SELECT COUNT(DISTINCT firebaseUID) AS total_unique_firebaseUID FROM log_user_login WHERE firebaseUID IS NOT NULL   AND created_at >= DATE_SUB(NOW(), INTERVAL 1 DAY);
```

## DAU WEEK
```
SELECT 
    DATE(created_at) AS tanggal,
    COUNT(DISTINCT firebaseUID) AS total_unique_firebaseUID
FROM log_user_login
WHERE firebaseUID IS NOT NULL
  AND created_at >= DATE_SUB(NOW(), INTERVAL 7 DAY)
GROUP BY DATE(created_at)
ORDER BY tanggal DESC;
```

## MAU
```
SELECT COUNT(DISTINCT firebaseUID) AS total_unique_firebaseUID FROM log_user_login WHERE firebaseUID IS NOT NULL   AND created_at >= DATE_SUB(NOW(), INTERVAL 1 MONTH);
```

## LAST WEEK
```
SELECT 
    DATE(created_at) AS tanggal,
    COUNT(DISTINCT firebaseUID) AS total_unique_firebaseUID
FROM log_user_login
WHERE firebaseUID IS NOT NULL
  AND created_at >= DATE_SUB(NOW(), INTERVAL 1 MONTH)
GROUP BY DATE(created_at)
ORDER BY tanggal DESC;
```
## IN A MONTH
```
SELECT 
    DATE(created_at) AS tanggal,
    COUNT(DISTINCT firebaseUID) AS total_unique_firebaseUID
FROM log_user_login
WHERE firebaseUID IS NOT NULL
  AND created_at >= DATE_FORMAT(NOW(), '%Y-%m-01')
GROUP BY DATE(created_at)
ORDER BY tanggal DESC;
```