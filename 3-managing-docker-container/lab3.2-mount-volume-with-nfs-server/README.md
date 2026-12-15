# Lab 3.2  Mount Volume with NFS Server


<details>
<summary>
<h3 style="display:inline">1. Create Working Directory & NFS Server with docker</h3>
</summary>

---

> Run in Node 1

- Create working directory
```
sudo mkdir -p /data/nfs-storage01/
```
<p align="left">
    <img src="../../images/3/lab3.2/create_directory.png" width="100%" alt="Search Redis" />
</p>

- Create the NFS Server with docker.

```
docker run -itd --privileged --restart unless-stopped -e SHARED_DIRECTORY=/data -v /data/nfs-storage01:/data -p 2049:2049 registry.adinusa.id/btacademy/nfs-server-alpine:12
```

`--privileged` : Memberikan hak akses luas hampir setara root di host kepada proses di dalam container (termasuk akses ke kernel modules/perangkat/operasi jaringan tertentu yang sering dibutuhkan NFS server di dalam container).

`--restart unless-stopped` : Mengatur agar Docker otomatis menyalakan kembali container jika crash atau setelah daemon/mesin di-restart, kecuali jika container dihentikan secara manual (docker stop).

`-e SHARED_DIRECTORY=/data` : Menetapkan environment variable SHARED_DIRECTORY bernilai /data di dalam container untuk menentukan direktori yang dibagikan oleh server NFS di dalam container.

`-v /data/nfs-storage01:/data` : Melakukan bind mount dari direktori /data/nfs-storage01 pada host ke direktori /data di dalam container, sehingga berkas yang dibagikan lewat NFS tersimpan langsung di /data/nfs-storage01 pada host.

`-p 2049:2049` : Memetakan port 2049 pada host ke port 2049 di dalam container (port standar NFSv3/NFSv4).


<p align="left">
    <img src="../../images/3/lab3.2/mount_volume.png" width="100%" alt="Search Redis" />
</p>

</details>

<details>
<summary>
<h3 style="display:inline">2. Install the necessary packages, mount the volume on the NFS client and then create a file to check out the volume.</h3>
</summary>

---

> Run in Node 2


```
ssh 10.7.7.20
sudo apt install nfs-client -y
sudo mount -v -t nfs4 10.7.7.10:/ /mnt
df -h

sudo touch /mnt/file1.txt
sudo touch /mnt/file2.txt
exit
```


<p align="left">
    <img src="../../images/3/lab3.2/install_nfs_client.png" width="100%" alt="Search Redis" />
</p>
<p align="left">
    <img src="../../images/3/lab3.2/mount_nfs.png" width="100%" alt="Search Redis" />
</p>

</details>

<details>
<summary>
<h3 style="display:inline">3. Verification</h3>
</summary>

---

> Run in Node 1


```
ls /data/nfs-storage01/
```


<p align="left">
    <img src="../../images/3/lab3.2/check_files.png" width="100%" alt="Search Redis" />
</p>

</details>

## Troubleshooting

### Issue: NFS Server Port 2049 Conflict

**Gejala:** NFS server container gagal start dengan error `bind: address already in use` pada port 2049.
**Penyebab:** Port 2049 di host sudah digunakan oleh proses lain atau NFS server lain yang masih running.
**Penyelesaian:**
1. Cek proses yang menggunakan port 2049:
   ```powershell
   sudo ss -tulnp | grep -E ':2049\b' || true
   docker ps -a --filter "publish=2049"
   ```

    - `ss` : Utilitas modern pengganti netstat untuk menampilkan informasi soket dan koneksi jaringan di Linux.

    - `-tulnp` :

    - `-t` : Menampilkan soket TCP.

    - `-u` : Menampilkan soket UDP (NFS sering juga memakai UDP/TCP).

    - `-l` : Menampilkan soket yang berstatus LISTEN (sedang menunggu koneksi masuk).

    - `-n` : Menampilkan alamat IP dan nomor port secara numerik (tidak menerjemahkan ke nama host atau nama layanan seperti nfs).

    - `-p` : Menampilkan proses (nama proses, PID, dan file descriptor) yang membuka soket tersebut.

    - `| (pipe)` : Mengalirkan output dari ss sebagai input ke perintah grep.

    - `grep -E ':2049\b'` : Menyaring baris yang mengandung :2049 diikuti batas kata (\b), sehingga :2049 cocok tetapi :20490 tidak ikut terambil.

    - `|| true` : Jika tidak ada baris yang cocok dengan :2049\b, grep mengembalikan exit code 1 (gagal); || true memaksa keseluruhan baris perintah mengembalikan exit code 0 (berhasil) agar tidak memicu error pada skrip atau chaining perintah.


2. Matikan proses tersebut, atau gunakan port host yang berbeda (misal 20491:2049):
    ```powershell
    docker rm -f CONTAINER_NAME 2>/dev/null || true
    ```

   ```powershell
   docker run -itd --privileged --restart unless-stopped -e SHARED_DIRECTORY=/data -v /data/nfs-storage01:/data -p 20491:2049 registry.adinusa.id/btacademy/nfs-server-alpine:12
   ```

### Issue: NFS Mount Permission Denied / Connection Refused

**Gejala:** Client NFS gagal mount dengan error `permission denied` atau `connection refused` saat menjalankan `sudo mount -t nfs4 <ip-server>:/ /mnt`.
**Penyebab:** NFS server tidak running, port 2049 tidak terbuka di firewall, atau alamat IP server salah.
**Penyelesaian:**
1. Pastikan NFS server container running:
   ```powershell
   docker ps | grep nfs-server
   ```
2. Cek koneksi ke NFS server dari client:
   ```powershell
   showmount -e <ip-nfs-server>
   ```
3. Pastikan IP NFS server yang digunakan pada perintah mount sudah benar.

