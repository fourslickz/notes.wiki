## STEP 1 — Masuk sebagai postgres (superuser)
```
sudo -u postgres psql
```

## STEP 2 — Buat Database
```
CREATE DATABASE ms_auth_db;
```

## STEP 3 — Buat User Khusus Microservice
```
CREATE USER ms_auth_user WITH ENCRYPTED PASSWORD 'StrongPassword123!';
```

## STEP 4 — Beri Akses Connect ke Database
```
GRANT CONNECT ON DATABASE ms_auth_db TO ms_auth_user;
```

## STEP 5 — Masuk ke Database
```
\c ms_auth_db
```

## STEP 6 — Buat Schema Khusus untuk Microservice
```
CREATE SCHEMA ms_auth AUTHORIZATION ms_auth_user;
```

## STEP 7 — Beri Hak Pakai Schema
```
GRANT USAGE ON SCHEMA ms_auth TO ms_auth_user;
GRANT CREATE ON SCHEMA ms_auth TO ms_auth_user;
```

## STEP 8 — Set Default Schema untuk User
```
ALTER ROLE ms_auth_user SET search_path TO ms_auth;
```

## STEP 9 — Atur Default Privileges (Penting!)
```
ALTER DEFAULT PRIVILEGES IN SCHEMA ms_auth
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO ms_auth_user;

ALTER DEFAULT PRIVILEGES IN SCHEMA ms_auth
GRANT USAGE ON SEQUENCES TO ms_auth_user;
```