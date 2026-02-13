## USER GROWTH 
```
use Carbon\Carbon;
$total = Profile::where('created_at', '>=', Carbon::now()->subDays(7))->count();
```

## DAU
```
SELECT COUNT(DISTINCT firebaseUID) AS total_unique_firebaseUID FROM log_user_login WHERE firebaseUID IS NOT NULL   AND created_at >= DATE_SUB(NOW(), INTERVAL 1 DAY);
```

## MAU
```
SELECT COUNT(DISTINCT firebaseUID) AS total_unique_firebaseUID FROM log_user_login WHERE firebaseUID IS NOT NULL   AND created_at >= DATE_SUB(NOW(), INTERVAL 1 MONTH);
```