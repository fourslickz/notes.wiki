# PostgreSQL Slow Query Monitoring dengan Grafana

Panduan instalasi monitoring **PostgreSQL Slow Query** menggunakan:

-   PostgreSQL 15.17
-   `pg_stat_statements`
-   `postgres_exporter` v0.20.1
-   Prometheus
-   Grafana

Target database:

``` text
pramuka_gamification_db_prod
```

## 1. Arsitektur

``` text
┌─────────────────────────────────────┐
│ PostgreSQL Server                   │
│                                     │
│ PostgreSQL 15.17                    │
│ pramuka_gamification_db_prod        │
│ pg_stat_statements                  │
│                                     │
│ postgres_exporter :9187             │
└──────────────────┬──────────────────┘
                   │
                   │ HTTP :9187
                   │
                   ▼
┌─────────────────────────────────────┐
│ Monitoring Server                   │
│                                     │
│ Prometheus :9090                    │
│        │                            │
│        ▼                            │
│ Grafana :3000                       │
└─────────────────────────────────────┘
```

PostgreSQL Server:

``` text
10.130.249.232
```

------------------------------------------------------------------------

## 2. Environment PostgreSQL

Versi:

``` text
PostgreSQL 15.17
Ubuntu 22.04
```

Config:

``` text
/etc/postgresql/15/main/postgresql.conf
```

Data directory:

``` text
/var/lib/postgresql/15/main
```

------------------------------------------------------------------------

## 3. Aktifkan `pg_stat_statements`

Cek:

``` sql
SHOW shared_preload_libraries;
```

Jika kosong, edit:

``` bash
sudo nano /etc/postgresql/15/main/postgresql.conf
```

Set:

``` conf
shared_preload_libraries = 'pg_stat_statements'
```

Jika sudah ada library lain:

``` conf
shared_preload_libraries = 'library_lain,pg_stat_statements'
```

Restart:

``` bash
sudo systemctl restart postgresql
```

Cek:

``` bash
sudo systemctl status postgresql --no-pager
```

Verifikasi:

``` bash
sudo -u postgres psql
```

``` sql
SHOW shared_preload_libraries;
```

Harus terdapat:

``` text
pg_stat_statements
```

------------------------------------------------------------------------

## 4. Aktifkan Extension

Masuk ke database:

``` sql
\c pramuka_gamification_db_prod
```

Buat extension:

``` sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
```

Verifikasi:

``` sql
SELECT extname, extversion
FROM pg_extension
WHERE extname = 'pg_stat_statements';
```

Test:

``` sql
SELECT count(*)
FROM pg_stat_statements;
```

------------------------------------------------------------------------

## 5. Buat User PostgreSQL untuk Exporter

Masuk sebagai administrator:

``` bash
sudo -u postgres psql
```

Buat user:

``` sql
CREATE USER postgres_exporter
WITH PASSWORD 'PASSWORD_KUAT';
```

Berikan role monitoring:

``` sql
GRANT pg_monitor TO postgres_exporter;
```

Beri akses database:

``` sql
GRANT CONNECT
ON DATABASE pramuka_gamification_db_prod
TO postgres_exporter;
```

------------------------------------------------------------------------

## 6. Test User Exporter

``` bash
psql \
  -h 127.0.0.1 \
  -U postgres_exporter \
  -d pramuka_gamification_db_prod
```

Test:

``` sql
SELECT current_user, current_database();
```

Test akses:

``` sql
SELECT count(*)
FROM pg_stat_statements;
```

Jika berhasil, user exporter sudah bisa membaca statistik PostgreSQL.

------------------------------------------------------------------------

## 7. Install `postgres_exporter`

Versi:

``` text
v0.20.1
```

Cek architecture:

``` bash
uname -m
```

Untuk `x86_64`:

``` bash
cd /tmp

wget https://github.com/prometheus-community/postgres_exporter/releases/download/v0.20.1/postgres_exporter-0.20.1.linux-amd64.tar.gz

tar -xzf postgres_exporter-0.20.1.linux-amd64.tar.gz
```

Copy binary:

``` bash
sudo cp \
  postgres_exporter-0.20.1.linux-amd64/postgres_exporter \
  /usr/local/bin/postgres_exporter
```

Permission:

``` bash
sudo chown root:root /usr/local/bin/postgres_exporter
sudo chmod 755 /usr/local/bin/postgres_exporter
```

Cek:

``` bash
/usr/local/bin/postgres_exporter --version
```

Expected:

``` text
postgres_exporter, version 0.20.1
```

------------------------------------------------------------------------

## 8. Buat Linux User

``` bash
sudo useradd \
  --system \
  --no-create-home \
  --shell /usr/sbin/nologin \
  postgres_exporter
```

Cek:

``` bash
id postgres_exporter
```

------------------------------------------------------------------------

## 9. Konfigurasi Exporter

Buat directory:

``` bash
sudo mkdir -p /etc/postgres_exporter
```

Buat file:

``` bash
sudo nano /etc/postgres_exporter/postgres_exporter.env
```

Isi:

``` env
DATA_SOURCE_NAME=postgresql://postgres_exporter:PASSWORD_KAMU@127.0.0.1:5432/pramuka_gamification_db_prod?sslmode=disable
```

Jika password memiliki karakter khusus seperti:

``` text
@
#
/
:
%
```

password harus di-URL-encode karena digunakan dalam connection URL.

Amankan:

``` bash
sudo chown root:postgres_exporter \
  /etc/postgres_exporter/postgres_exporter.env

sudo chmod 640 \
  /etc/postgres_exporter/postgres_exporter.env
```

------------------------------------------------------------------------

## 10. Buat Systemd Service

Buat:

``` bash
sudo nano /etc/systemd/system/postgres_exporter.service
```

Isi:

``` ini
[Unit]
Description=Prometheus PostgreSQL Exporter
Wants=network-online.target
After=network-online.target postgresql.service

[Service]
Type=simple
User=postgres_exporter
Group=postgres_exporter

EnvironmentFile=/etc/postgres_exporter/postgres_exporter.env

ExecStart=/usr/local/bin/postgres_exporter \
  --web.listen-address=0.0.0.0:9187 \
  --collector.stat_statements

Restart=always
RestartSec=5

NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true

[Install]
WantedBy=multi-user.target
```

Reload:

``` bash
sudo systemctl daemon-reload
```

Enable:

``` bash
sudo systemctl enable postgres_exporter
```

Start:

``` bash
sudo systemctl start postgres_exporter
```

------------------------------------------------------------------------

## 11. Cek Exporter

``` bash
sudo systemctl status postgres_exporter --no-pager
```

Jika gagal:

``` bash
sudo journalctl \
  -u postgres_exporter \
  -n 100 \
  --no-pager
```

------------------------------------------------------------------------

## 12. Test Metrics

``` bash
curl -s http://127.0.0.1:9187/metrics
```

Test PostgreSQL:

``` bash
curl -s http://10.130.249.232:9187/metrics \
  | grep '^pg_up'
```

Expected:

``` text
pg_up 1
```

------------------------------------------------------------------------

## 13. Test `stat_statements`

``` bash
curl -s http://10.130.249.232:9187/metrics \
  | grep -i 'stat_statements' \
  | head -30
```

Cari:

``` text
pg_scrape_collector_success{collector="stat_statements"} 1
```

Metric yang tersedia pada setup ini:

``` text
pg_stat_statements_block_read_seconds_total
pg_stat_statements_block_write_seconds_total
pg_stat_statements_calls_total
pg_stat_statements_rows_total
pg_stat_statements_seconds_total
```

------------------------------------------------------------------------

## 14. Test dari Monitoring Server

Dari server Prometheus:

``` bash
curl -s http://10.130.249.232:9187/metrics \
  | grep '^pg_up'
```

Expected:

``` text
pg_up 1
```

------------------------------------------------------------------------

## 15. Firewall

Port exporter:

``` text
9187/TCP
```

Jangan expose port 9187 ke public internet.

Idealnya:

``` text
Prometheus VM
     │
     │ TCP 9187
     ▼
PostgreSQL VM
```

Contoh UFW:

``` bash
sudo ufw allow from IP_PROMETHEUS to any port 9187 proto tcp
```

Cek:

``` bash
sudo ufw status
```

------------------------------------------------------------------------

## 16. Konfigurasi Prometheus

Cari config:

``` bash
sudo find /etc/prometheus \
  -type f \
  \( -name '*.yml' -o -name '*.yaml' \)
```

Biasanya:

``` text
/etc/prometheus/prometheus.yml
```

Backup:

``` bash
sudo cp \
  /etc/prometheus/prometheus.yml \
  /etc/prometheus/prometheus.yml.bak
```

Edit:

``` bash
sudo nano /etc/prometheus/prometheus.yml
```

Tambahkan:

``` yaml
  - job_name: 'postgres-gamification'
    static_configs:
      - targets:
          - '10.130.249.232:9187'
        labels:
          service: 'postgresql'
          database: 'pramuka_gamification_db_prod'
          environment: 'production'
```

Contoh:

``` yaml
scrape_configs:

  - job_name: 'prometheus'
    static_configs:
      - targets:
          - 'localhost:9090'

  - job_name: 'postgres-gamification'
    static_configs:
      - targets:
          - '10.130.249.232:9187'
        labels:
          service: 'postgresql'
          database: 'pramuka_gamification_db_prod'
          environment: 'production'
```

------------------------------------------------------------------------

## 17. Validate Prometheus

``` bash
promtool check config /etc/prometheus/prometheus.yml
```

Expected:

``` text
SUCCESS: /etc/prometheus/prometheus.yml is valid prometheus config file syntax
```

Reload:

``` bash
sudo systemctl reload prometheus
```

Jika reload tidak tersedia:

``` bash
sudo systemctl restart prometheus
```

------------------------------------------------------------------------

## 18. Test Prometheus Target

Buka:

``` text
http://IP_PROMETHEUS:9090/targets
```

Cari:

``` text
postgres-gamification
```

Status harus:

``` text
UP
```

Test PromQL:

``` promql
up{job="postgres-gamification"}
```

Expected:

``` text
1
```

------------------------------------------------------------------------

## 19. Test Metric Slow Query

Query calls:

``` promql
pg_stat_statements_calls_total{
  job="postgres-gamification"
}
```

Execution time:

``` promql
pg_stat_statements_seconds_total{
  job="postgres-gamification"
}
```

Rows:

``` promql
pg_stat_statements_rows_total{
  job="postgres-gamification"
}
```

Block read:

``` promql
pg_stat_statements_block_read_seconds_total{
  job="postgres-gamification"
}
```

Block write:

``` promql
pg_stat_statements_block_write_seconds_total{
  job="postgres-gamification"
}
```

------------------------------------------------------------------------

# 20. PostgreSQL Datasource Grafana

Datasource:

``` text
grafana-postgresql-datasource-gamification
```

UID:

``` text
afxsibohenv9ce
```

Database:

``` text
pramuka_gamification_db_prod
```

Host:

``` text
10.130.249.232:5432
```

User:

``` text
postgres_exporter
```

------------------------------------------------------------------------

# 21. Dashboard Grafana

Dashboard menggunakan dua datasource:

``` text
Prometheus
    │
    ├── Query Calls/sec
    ├── Execution Time/sec
    ├── Rows/sec
    ├── Block Read
    ├── Block Write
    └── PostgreSQL UP

PostgreSQL
    │
    ├── Top Slow Queries
    ├── Top Total Execution Time
    └── Most Executed Queries
```

## Top 20 Slow Queries

Datasource:

``` text
PostgreSQL
```

Query:

``` sql
SELECT
    queryid,
    calls,
    ROUND(mean_exec_time::numeric, 2) AS avg_ms,
    ROUND(max_exec_time::numeric, 2) AS max_ms,
    ROUND(total_exec_time::numeric, 2) AS total_ms,
    rows,
    query
FROM pg_stat_statements
WHERE dbid = (
    SELECT oid
    FROM pg_database
    WHERE datname = 'pramuka_gamification_db_prod'
)
AND calls > 0
ORDER BY mean_exec_time DESC
LIMIT 20;
```

## Top berdasarkan Total Execution Time

``` sql
SELECT
    queryid,
    calls,
    ROUND(mean_exec_time::numeric, 2) AS avg_ms,
    ROUND(max_exec_time::numeric, 2) AS max_ms,
    ROUND(total_exec_time::numeric, 2) AS total_ms,
    rows,
    query
FROM pg_stat_statements
WHERE dbid = (
    SELECT oid
    FROM pg_database
    WHERE datname = 'pramuka_gamification_db_prod'
)
AND calls > 0
ORDER BY total_exec_time DESC
LIMIT 20;
```

## Top Most Executed Query

``` sql
SELECT
    queryid,
    calls,
    ROUND(mean_exec_time::numeric, 2) AS avg_ms,
    ROUND(total_exec_time::numeric, 2) AS total_ms,
    rows,
    query
FROM pg_stat_statements
WHERE dbid = (
    SELECT oid
    FROM pg_database
    WHERE datname = 'pramuka_gamification_db_prod'
)
ORDER BY calls DESC
LIMIT 20;
```

------------------------------------------------------------------------

# 22. Prometheus Dashboard Queries

## Query Calls/sec

``` promql
sum(
  rate(
    pg_stat_statements_calls_total{
      job="postgres-gamification",
      datname="pramuka_gamification_db_prod"
    }[5m]
  )
)
```

## Execution Time/sec

``` promql
sum(
  rate(
    pg_stat_statements_seconds_total{
      job="postgres-gamification",
      datname="pramuka_gamification_db_prod"
    }[5m]
  )
)
```

## Rows/sec

``` promql
sum(
  rate(
    pg_stat_statements_rows_total{
      job="postgres-gamification",
      datname="pramuka_gamification_db_prod"
    }[5m]
  )
)
```

## Block Read

``` promql
sum(
  rate(
    pg_stat_statements_block_read_seconds_total{
      job="postgres-gamification",
      datname="pramuka_gamification_db_prod"
    }[5m]
  )
)
```

## Block Write

``` promql
sum(
  rate(
    pg_stat_statements_block_write_seconds_total{
      job="postgres-gamification",
      datname="pramuka_gamification_db_prod"
    }[5m]
  )
)
```

## PostgreSQL Status

``` promql
up{
  job="postgres-gamification"
}
```

------------------------------------------------------------------------

# 23. Dashboard Layout

``` text
PostgreSQL - Gamification Slow Query
│
├── PostgreSQL Status
├── Query Calls / sec
├── Execution Time / sec
├── Rows / sec
│
├── Query Calls / Second
├── Query Execution Time / Second
│
├── Block Read Time / Second
├── Block Write Time / Second
│
├── Top 20 Slow Queries
│
├── Top 20 Queries
│   └── Total Execution Time
│
└── Top 20 Most Executed Queries
```

------------------------------------------------------------------------

# 24. Slow Query yang Ditemukan

Saat analisis awal, query berikut menjadi query paling berat:

``` text
Query ID:
-9113787273790285623
```

Statistik:

``` text
Calls      : 358
Average    : 1903.90 ms
Total      : 681597.59 ms
Percentage : 66.32%
```

Query melakukan aggregation:

``` sql
WITH aggregated AS (
    SELECT
        anggota_id,
        SUM(total_point) AS total_point,
        MAX(updated_at) AS updated_at
    FROM gamification_leaderboard
    WHERE deleted_at IS NULL
    GROUP BY anggota_id
)
```

Tabel:

``` text
gamification_leaderboard
```

Statistik tabel saat analisis:

``` text
Live rows : 953,802
Dead rows : 99,441
Total     : 601 MB
Table     : 108 MB
Indexes   : 493 MB
```

Query ini menjadi kandidat utama untuk optimasi selanjutnya.

------------------------------------------------------------------------

# 25. Maintenance `pg_stat_statements`

Lihat statistik:

``` sql
SELECT
    queryid,
    calls,
    mean_exec_time,
    total_exec_time,
    query
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 20;
```

Reset statistik:

``` sql
SELECT pg_stat_statements_reset();
```

> Hati-hati: reset akan menghapus statistik yang sedang dikumpulkan.
> Sebaiknya reset hanya ketika diperlukan, misalnya setelah optimasi
> query dan ingin membuat baseline baru.

------------------------------------------------------------------------

# 26. Troubleshooting

## Exporter tidak running

``` bash
sudo systemctl status postgres_exporter
```

Log:

``` bash
sudo journalctl \
  -u postgres_exporter \
  -n 100 \
  --no-pager
```

## PostgreSQL tidak terdeteksi

``` bash
curl -s http://127.0.0.1:9187/metrics \
  | grep '^pg_up'
```

Expected:

``` text
pg_up 1
```

## `stat_statements` gagal

``` bash
curl -s http://127.0.0.1:9187/metrics \
  | grep 'stat_statements'
```

Cari:

``` text
pg_scrape_collector_success{collector="stat_statements"} 1
```

## Prometheus target DOWN

Dari Prometheus server:

``` bash
curl -s http://10.130.249.232:9187/metrics \
  | grep '^pg_up'
```

Expected:

``` text
pg_up 1
```

## Cek port exporter

``` bash
sudo ss -lntp | grep 9187
```

Expected:

``` text
0.0.0.0:9187
```

------------------------------------------------------------------------

# 27. Checklist

``` text
[✓] PostgreSQL 15.17
[✓] pg_stat_statements enabled
[✓] Extension pg_stat_statements
[✓] User postgres_exporter
[✓] GRANT pg_monitor
[✓] postgres_exporter v0.20.1
[✓] Exporter :9187
[✓] pg_up = 1
[✓] stat_statements collector = 1
[✓] Monitoring VM bisa akses :9187
[✓] Prometheus scrape target
[✓] Prometheus target UP
[✓] pg_stat_statements metrics masuk Prometheus
[✓] PostgreSQL datasource Grafana
[✓] Grafana dashboard
```

## Final Architecture

``` text
                    PRODUCTION
┌────────────────────────────────────────────┐
│ PostgreSQL Server                          │
│ 10.130.249.232                             │
│                                            │
│ PostgreSQL 15.17                           │
│       │                                    │
│       ├── pramuka_gamification_db_prod     │
│       │                                    │
│       └── pg_stat_statements               │
│                    │                       │
│                    ▼                       │
│           postgres_exporter                │
│                    │                       │
│                  :9187                     │
└────────────────────┼───────────────────────┘
                     │
                     │ metrics
                     ▼
┌────────────────────────────────────────────┐
│ MONITORING VM                              │
│                                            │
│ Prometheus                                 │
│      │                                     │
│      ▼                                     │
│ Grafana                                    │
│                                            │
│ PostgreSQL Slow Query Dashboard             │
└────────────────────────────────────────────┘
```
