# Panduan Instalasi NFS Storage untuk Kubernetes

Panduan ini menjelaskan cara menginstal **NFS Server** dan menghubungkannya ke **Kubernetes** menggunakan **NFS CSI Driver (`nfs.csi.k8s.io`)**.

---

# Topologi

```text
                    +----------------------+
                    |  Kubernetes Cluster  |
                    |                      |
                    |  nfs.csi.k8s.io      |
                    +----------+-----------+
                               |
                      NFS Protocol (2049)
                               |
                               |
                    +----------v-----------+
                    |     NFS Server       |
                    | 10.130.249.216       |
                    |                      |
                    | /srv/nfs/laravel     |
                    +----------------------+
```

---

# Prasyarat

- Ubuntu Server 22.04 / 24.04
- Kubernetes Cluster
- Helm 3
- Akses root / sudo
- Port TCP 2049 terbuka antar node Kubernetes dan NFS Server

---

# 1. Install NFS Server

Update package

```bash
sudo apt update
sudo apt upgrade -y
```

Install NFS Server

```bash
sudo apt install -y nfs-kernel-server
```

Verifikasi

```bash
systemctl status nfs-kernel-server
```

---

# 2. Membuat Direktori Share

```bash
sudo mkdir -p /srv/nfs/laravel
```

Berikan permission.

Untuk pengujian:

```bash
sudo chmod -R 777 /srv/nfs/laravel
```

Atau

```bash
sudo chown -R nobody:nogroup /srv/nfs/laravel
```

> **Catatan**
>
> Untuk production gunakan permission sesuai user aplikasi, jangan selalu menggunakan `777`.

---

# 3. Konfigurasi Export NFS

Edit file:

```bash
sudo nano /etc/exports
```

Tambahkan:

```text
/srv/nfs/laravel *(rw,sync,no_subtree_check,no_root_squash)
```

Atau lebih aman menggunakan subnet internal Kubernetes:

```text
/srv/nfs/laravel 10.130.0.0/16(rw,sync,no_subtree_check,no_root_squash)
```

Reload konfigurasi:

```bash
sudo exportfs -ra
```

Verifikasi:

```bash
sudo exportfs -v
```

Contoh output:

```text
/srv/nfs/laravel
```

---

# 4. Menjalankan Service NFS

```bash
sudo systemctl enable nfs-kernel-server
sudo systemctl restart nfs-kernel-server
```

Cek status:

```bash
sudo systemctl status nfs-kernel-server
```

---

# 5. Firewall

Jika menggunakan UFW:

```bash
sudo ufw allow from 10.130.0.0/16 to any port 2049 proto tcp
```

atau

```bash
sudo ufw allow 2049/tcp
```

---

# 6. Pengujian dari Node Kubernetes

Install client NFS

```bash
sudo apt install -y nfs-common
```

Lihat export

```bash
showmount -e 10.130.249.216
```

Contoh:

```text
Export list for 10.130.249.216:
/srv/nfs/laravel
```

Tes mount

```bash
sudo mkdir -p /mnt/test

sudo mount -t nfs \
10.130.249.216:/srv/nfs/laravel \
/mnt/test
```

Tes write

```bash
touch /mnt/test/test.txt
```

Unmount

```bash
sudo umount /mnt/test
```

---

# 7. Install NFS CSI Driver

Tambah repository Helm

```bash
helm repo add csi-driver-nfs https://raw.githubusercontent.com/kubernetes-csi/csi-driver-nfs/master/charts

helm repo update
```

Install

```bash
helm install csi-driver-nfs \
csi-driver-nfs/csi-driver-nfs \
--namespace kube-system
```

Verifikasi

```bash
kubectl get pods -n kube-system | grep nfs
```

Output:

```text
csi-nfs-controller-xxxx
csi-nfs-node-xxxxx
```

---

# 8. Membuat StorageClass

Buat file `storageclass.yaml`

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: nfs-rwx

provisioner: nfs.csi.k8s.io

reclaimPolicy: Retain

volumeBindingMode: Immediate

allowVolumeExpansion: true
```

Apply

```bash
kubectl apply -f storageclass.yaml
```

Cek

```bash
kubectl get storageclass
```

---

# 9. Membuat PersistentVolume

Buat file `pv.yaml`

```yaml
apiVersion: v1
kind: PersistentVolume

metadata:
  name: laravel-storage-pv

spec:
  capacity:
    storage: 40Gi

  accessModes:
    - ReadWriteMany

  storageClassName: nfs-rwx

  persistentVolumeReclaimPolicy: Retain

  csi:
    driver: nfs.csi.k8s.io

    volumeHandle: laravel-storage-pv

    volumeAttributes:
      server: 10.130.249.216
      share: /srv/nfs/laravel
```

Apply

```bash
kubectl apply -f pv.yaml
```

Verifikasi

```bash
kubectl get pv
```

---

# 10. Membuat PersistentVolumeClaim

Buat file `pvc.yaml`

```yaml
apiVersion: v1
kind: PersistentVolumeClaim

metadata:
  name: laravel-storage

spec:
  accessModes:
    - ReadWriteMany

  storageClassName: nfs-rwx

  resources:
    requests:
      storage: 40Gi
```

Apply

```bash
kubectl apply -f pvc.yaml
```

Cek

```bash
kubectl get pvc
```

Status harus:

```text
Bound
```

---

# 11. Menggunakan PVC pada Deployment

```yaml
spec:
  containers:
    - name: laravel

      image: your-image

      volumeMounts:
        - name: storage
          mountPath: /var/www/html/storage

  volumes:
    - name: storage

      persistentVolumeClaim:
        claimName: laravel-storage
```

---

# 12. Verifikasi

## StorageClass

```bash
kubectl get sc
```

---

## PersistentVolume

```bash
kubectl get pv
```

---

## PersistentVolumeClaim

```bash
kubectl get pvc -A
```

---

## Detail PV

```bash
kubectl describe pv laravel-storage-pv
```

Contoh:

```text
Driver : nfs.csi.k8s.io
Server : 10.130.249.216
Share  : /srv/nfs/laravel
```

---

## Cek Mount di Pod

```bash
kubectl exec -it <pod> -- df -h
```

atau

```bash
kubectl exec -it <pod> -- mount | grep nfs
```

Output:

```text
10.130.249.216:/srv/nfs/laravel
```

---

## Tes Write

```bash
kubectl exec -it <pod> -- touch /var/www/html/storage/test.txt
```

Jika berhasil berarti koneksi ke NFS berjalan dengan baik.

---

# Troubleshooting

## PVC Pending

```bash
kubectl describe pvc <nama-pvc>
```

---

## PV Tidak Bound

```bash
kubectl describe pv <nama-pv>
```

Pastikan:

- StorageClass sama
- Capacity mencukupi
- AccessMode sesuai

---

## CSI Driver Tidak Berjalan

```bash
kubectl get pods -n kube-system | grep nfs
```

Lihat log

```bash
kubectl logs -n kube-system deployment/csi-nfs-controller
```

---

## Tidak Bisa Mount

Tes dari node

```bash
showmount -e 10.130.249.216
```

Jika gagal:

- cek firewall
- cek service NFS
- cek `/etc/exports`

---

## Permission Denied

Cek permission

```bash
ls -lah /srv/nfs
```

atau

```bash
chmod -R 777 /srv/nfs/laravel
```

(Hanya untuk testing)

---

## Melihat Export

```bash
sudo exportfs -v
```

---

# Struktur Akhir

```text
NFS SERVER
10.130.249.216

└── /srv
    └── nfs
        └── laravel

Kubernetes
│
├── StorageClass
│      nfs-rwx
│
├── PersistentVolume
│      laravel-storage-pv
│
├── PersistentVolumeClaim
│      laravel-storage
│
└── Deployment
       mountPath:
/var/www/html/storage
```

---

# Ringkasan Perintah

```bash
# NFS Server
sudo apt install -y nfs-kernel-server

sudo mkdir -p /srv/nfs/laravel

sudo nano /etc/exports

sudo exportfs -ra

sudo exportfs -v

sudo systemctl restart nfs-kernel-server

# Client
showmount -e 10.130.249.216

# Kubernetes
kubectl get sc

kubectl get pv

kubectl get pvc

kubectl describe pv laravel-storage-pv

kubectl exec -it <pod> -- df -h

kubectl exec -it <pod> -- mount | grep nfs
```