**using default connection**
```
\DB::connection()->getPDO();
\DB::connection()->getDatabaseName();
```

***

**using custom-connection**
```
\DB::connection('custom-connection')->getPDO();
\DB::connection('custom-connection')->getDatabaseName();
```
