# NordVPN Ubuntu 22.04 — Dedicated IP Configuration

## Tujuan

Konfigurasi Ubuntu server agar koneksi internet keluar melalui **NordVPN Dedicated IP** dan tetap dapat mengakses jaringan LAN melalui interface `eno1`.

## Topologi

```text
                    INTERNET
                       |
                      eno0
                       |
                +--------------+
                | Ubuntu Server |
                |   NordVPN    |
                +------+-------+
                       |
                 NordVPN Tunnel
                       |
              Dedicated IP
              149.174.244.38

LAN / Internal Network
        |
       eno1
```

## Dedicated IP

| Parameter | Nilai |
|---|---|
| Dedicated IP | `149.174.244.38` |
| Location | Singapore |
| Server | Singapore #640 |
| Hostname | `sg640.nordvpn.com` |
| NordVPN Technology | NordLynx |

Verifikasi IP publik:

```bash
curl -4 ifconfig.me
```

Expected:

```text
149.174.244.38
```

## Konfigurasi NordVPN Saat Ini

```text
Technology: NORDLYNX
Firewall: enabled
Firewall Mark: 0xe1f1
Routing: enabled
User Consent: enabled
Kill Switch: disabled
Real-time protection: disabled
Notify: enabled
Tray: enabled
Auto-connect: enabled
Meshnet: disabled
DNS: disabled
LAN Discovery: disabled
Virtual Location: enabled
Post-quantum VPN: disabled
ARP Ignore: enabled
```

## Allowlisted Subnets

Subnet berikut sudah diizinkan melewati konfigurasi VPN/firewall:

```text
192.168.201.0/24
192.168.1.0/24
10.2.0.0/24
```

Jangan menghapus subnet tersebut jika masih digunakan untuk akses LAN/internal.

## Perintah Penting

### Cek status

```bash
nordvpn status
```

### Cek konfigurasi

```bash
nordvpn settings
```

### Cek IP publik

```bash
curl -4 ifconfig.me
```

Expected:

```text
149.174.244.38
```

### Connect Dedicated IP

```bash
nordvpn connect sg640
```

### Disconnect

```bash
nordvpn disconnect
```

### Enable auto-connect

Auto-connect saat ini sudah enabled.

Untuk memastikan:

```bash
sudo nordvpn set autoconnect on
```

Jika client NordVPN mendukung pemilihan server spesifik:

```bash
sudo nordvpn set autoconnect on sg640
```

Setelah itu verifikasi dengan:

```bash
nordvpn settings
```

## Kill Switch

Saat ini:

```text
Kill Switch: disabled
```

Kill Switch digunakan untuk mencegah traffic internet keluar melalui `eno0` apabila VPN terputus.

Jika tujuan server adalah **wajib menggunakan Dedicated IP `149.174.244.38`**, aktifkan:

```bash
sudo nordvpn set killswitch on
```

Kemudian:

```bash
nordvpn settings
```

Expected:

```text
Kill Switch: enabled
```

### Efek Kill Switch

VPN normal:

```text
Server -> eno0 -> NordVPN -> 149.174.244.38 -> Internet
```

VPN terputus:

```text
Server -> Internet
             X
        traffic blocked
```

Dengan demikian server tidak fallback menggunakan IP publik asli `eno0`.

> **Catatan:** sebelum mengaktifkan Kill Switch secara permanen pada server production, pastikan akses SSH/LAN dan subnet yang diperlukan sudah benar-benar di-allowlist.

## LAN / eno1

Internet berada di:

```text
eno0
```

LAN/internal network berada di:

```text
eno1
```

Karena beberapa subnet internal sudah di-allowlist, akses ke jaringan tersebut dapat tetap digunakan saat VPN aktif.

LAN Discovery saat ini:

```text
LAN Discovery: disabled
```

Tidak perlu mengaktifkan LAN Discovery jika subnet yang dibutuhkan sudah dimasukkan ke allowlist.

Untuk melihat IP interface:

```bash
ip -4 addr show eno0
ip -4 addr show eno1
```

Untuk melihat routing:

```bash
ip route
ip rule
```

## Recommended Target Configuration

Untuk server yang harus selalu menggunakan Dedicated IP:

```text
Technology       NORDLYNX
Firewall         enabled
Routing          enabled
Auto-connect     enabled
Kill Switch      enabled
Dedicated IP     149.174.244.38
Server           Singapore #640
LAN allowlist    enabled untuk subnet internal yang diperlukan
LAN Discovery    disabled (jika allowlist sudah cukup)
DNS              disabled
```

## Checklist Setelah Reboot

Setelah reboot:

```bash
nordvpn status
```

Pastikan status:

```text
Status: Connected
```

Kemudian:

```bash
curl -4 ifconfig.me
```

Harus menghasilkan:

```text
149.174.244.38
```

Cek akses LAN:

```bash
ping -c 3 <IP-LAN-eno1>
```

Cek routing:

```bash
ip route
```

## Troubleshooting

### IP bukan Dedicated IP

Jika:

```bash
curl -4 ifconfig.me
```

tidak menghasilkan:

```text
149.174.244.38
```

cek:

```bash
nordvpn status
```

dan:

```bash
nordvpn settings
```

### LAN tidak bisa diakses

Cek subnet `eno1`:

```bash
ip -4 addr show eno1
```

Pastikan subnet LAN sudah ada di allowlist.

Contoh:

```bash
sudo nordvpn allowlist add subnet 192.168.1.0/24
```

Pada versi CLI lama, command dapat menggunakan:

```bash
sudo nordvpn whitelist add subnet 192.168.1.0/24
```

### VPN terputus dan internet mati

Jika Kill Switch enabled, ini adalah perilaku yang diharapkan:

```text
VPN DOWN -> Internet BLOCKED
VPN UP   -> Internet kembali melalui Dedicated IP
```

Ini mencegah IP asli `eno0` digunakan sebagai fallback.

## Final Verification

Jalankan:

```bash
nordvpn status
nordvpn settings
curl -4 ifconfig.me
ip -4 addr show eno0
ip -4 addr show eno1
ip route
```

Target utama:

```text
NordVPN       : Connected
Dedicated IP  : 149.174.244.38
Auto-connect  : enabled
Kill Switch   : enabled (jika server wajib always-VPN)
LAN           : subnet internal tetap dapat diakses
```
