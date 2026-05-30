# Setup iSCSI Target Ubuntu 24.04 ke Windows (Berhasil)

## 1. Buat Partisi pada Disk

Cek disk:

```bash
lsblk
```

Buat GPT:

```bash
parted /dev/nvme0n1 --script mklabel gpt
```

Buat partisi penuh:

```bash
parted /dev/nvme0n1 --script mkpart primary 1MiB 100%
```

Verifikasi:

```bash
lsblk
```

Output:

```text
nvme0n1      1.8T
└─nvme0n1p1  1.8T
```

---

## 2. Install iSCSI Target

```bash
apt update
apt install targetcli-fb -y
```

Enable service:

```bash
systemctl enable --now target
```

---

## 3. Hapus Konfigurasi Lama

Masuk targetcli:

```bash
targetcli
```

Hapus target lama:

```bash
/iscsi delete iqn.2026-05.local.server:gamedisk
```

Hapus backstore lama:

```bash
/backstores/block delete gamedisk
```

Simpan:

```bash
saveconfig
```

---

## 4. Buat Target Baru

```bash
/iscsi create iqn.2026-05.local.server:gamedisk1
```

---

## 5. Buat Backstore

Gunakan partisi yang telah dibuat:

```bash
/backstores/block create gamedisk1 /dev/nvme0n1p1
```

Verifikasi:

```bash
cd /backstores/block/gamedisk1
info
```

Pastikan:

```text
readonly: False
```

---

## 6. Buat LUN

```bash
/iscsi/iqn.2026-05.local.server:gamedisk1/tpg1/luns create /backstores/block/gamedisk1
```

---

## 7. Konfigurasi TPG

Matikan authentication:

```bash
/iscsi/iqn.2026-05.local.server:gamedisk1/tpg1 set attribute authentication=0
```

Izinkan semua initiator:

```bash
/iscsi/iqn.2026-05.local.server:gamedisk1/tpg1 set attribute generate_node_acls=1
```

Penting:

```bash
/iscsi/iqn.2026-05.local.server:gamedisk1/tpg1 set attribute demo_mode_write_protect=0
```

```bash
/iscsi/iqn.2026-05.local.server:gamedisk1/tpg1 set attribute prod_mode_write_protect=0
```

Disable ACL cache:

```bash
/iscsi/iqn.2026-05.local.server:gamedisk1/tpg1 set attribute cache_dynamic_acls=0
```

---

## 8. Verifikasi Konfigurasi

```bash
/iscsi/iqn.2026-05.local.server:gamedisk1/tpg1 get attribute
```

Pastikan:

```text
authentication=0
generate_node_acls=1
demo_mode_write_protect=0
prod_mode_write_protect=0
cache_dynamic_acls=0
```

---

## 9. Simpan Konfigurasi

```bash
saveconfig
exit
```

Restart service:

```bash
systemctl restart target
```

---

## 10. Verifikasi Target

```bash
targetcli ls
```

Output:

```text
iqn.2026-05.local.server:gamedisk1
└── tpg1
    └── lun0 -> /backstores/block/gamedisk1
```

---

## 11. Koneksi dari Windows

Buka:

```text
iscsicpl
```

### Discovery

Masukkan:

* IP Ubuntu
* Port 3260

### Connect

Pilih target:

```text
iqn.2026-05.local.server:gamedisk1
```

Klik **Connect**.

---

## 12. Inisialisasi Disk di Windows

Buka CMD Administrator:

```cmd
diskpart
```

Scan ulang:

```cmd
rescan
```

Lihat disk:

```cmd
list disk
```

Pilih disk iSCSI:

```cmd
select disk X
```

Bersihkan:

```cmd
clean
```

Konversi GPT:

```cmd
convert gpt
```

Buat partisi:

```cmd
create partition primary
```

Format NTFS:

```cmd
format fs=ntfs quick
```

Assign drive letter:

```cmd
assign
```

Keluar:

```cmd
exit
```

---

## Root Cause

Penyebab utama disk selalu Read-Only adalah:

```text
demo_mode_write_protect=1
```

Akibatnya kernel Ubuntu mencatat:

```text
TARGET_CORE[iSCSI]: Detected WRITE_PROTECTED LUN Access
```

Solusi:

```bash
/iscsi/iqn.2026-05.local.server:gamedisk1/tpg1 set attribute demo_mode_write_protect=0
```

Kemudian buat ulang target dan reconnect dari Windows.
