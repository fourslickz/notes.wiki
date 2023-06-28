```
use Illuminate\Support\Facades\DB;

// This goes inside a migration file
DB::statement('ALTER TABLE users MODIFY COLUMN external_id VARCHAR(255) AFTER id');
```