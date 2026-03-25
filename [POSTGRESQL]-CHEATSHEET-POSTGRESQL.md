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
## STEP 10 — Set CREATEDB Privileges (Penting!)
```
ALTER USER pramuka_gamification_user CREATEDB;
```

***
## SHORTCUT
```
CREATE DATABASE pramuka_gamification_db_dev;
CREATE USER pramuka_gamification_user WITH ENCRYPTED PASSWORD 'XXXXXXXX';
GRANT CONNECT ON DATABASE pramuka_gamification_db_dev TO pramuka_gamification_user;
\c pramuka_gamification_db_dev
CREATE SCHEMA pramuka_gamification_db_dev AUTHORIZATION pramuka_gamification_user;
ALTER ROLE pramuka_gamification_user SET search_path TO pramuka_gamification_db_dev;
ALTER SCHEMA pramuka_gamification_db_dev OWNER TO pramuka_gamification_user;
```
## read only user
```
CREATE USER ferdi WITH PASSWORD 'password';

GRANT CONNECT ON DATABASE pramuka_gamification_db_prod TO ferdi;
\c pramuka_gamification_db_prod

GRANT USAGE ON SCHEMA public TO ferdi;
GRANT CREATE ON SCHEMA public TO ferdi;

GRANT SELECT, UPDATE ON ALL TABLES IN SCHEMA public TO ferdi;
ALTER DEFAULT PRIVILEGES IN SCHEMA public
GRANT SELECT, UPDATE ON TABLES TO ferdi;
```

***

## SELECT DB & CHECK SCHEMA
```
\c pramuka_gamification_db_prod
\dn
```
## SET PRIVILEGE
```
GRANT USAGE ON SCHEMA pramuka_gamification_db_prod TO ferdi;
GRANT SELECT, UPDATE ON ALL TABLES IN SCHEMA pramuka_gamification_db_prod TO ferdi
ALTER DEFAULT PRIVILEGES IN SCHEMA pramuka_gamification_db_prod
```
## CHECK PRIVILEGE
```
SELECT grantee, table_schema, table_name, privilege_type
FROM information_schema.table_privileges
WHERE grantee = 'ferdi';
```