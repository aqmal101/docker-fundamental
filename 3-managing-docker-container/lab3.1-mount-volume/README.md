# Lab 3.1: Mount Volume

<details>
<summary>
<h3 style="display:inline">1. Create Working Directory</h3>
</summary>

- Move to home directory
- Create Directory
- Move to directory that was created

<p align="left">
    <img src="../../images/3/lab3.1/create_directory.png" width="100%" alt="Search Redis" />
</p>

</details>

<details>
<summary>
<h3 style="display:inline">2. Create file and container for data volume with name my-volume.
</h3>
</summary>


- Create 10 empty files named file-1 to file-10 in the current directory
- Create a container and volume without running the container
- Copy file to container



<p align="left">
    <img src="../../images/3/lab3.1/create_volume.png" width="100%" alt="Search Redis" />
</p>

</details>

<details>
<summary>
<h3 style="display:inline">3. Running a container and mounting the volume.
</h3>
</summary>

`volumes-from my-volume`: Menyalin seluruh konfigurasi volume/mount dari container bernama my-volume (seperti anonymous volume pada /my-volume yang dibuat sebelumnya) ke container ubuntu yang baru dijalankan—sehingga keduanya mengakses ruang penyimpanan yang sama.


<p align="left">
    <img src="../../images/3/lab3.1/run_volume.png" width="100%" alt="Search Redis" />
</p>

</details>

## Troubleshooting

### Issue: Volume Not Mounted / Container Cannot Access Volume Data

**Gejala:** Data yang ditulis di container tidak muncul di volume (atau sebaliknya), atau container gagal start saat mount volume.
**Penyebab:** Path volume salah, volume belum dibuat, atau container tidak benar-benar mounting volume yang dimaksud.
**Penyelesaian:**
1. Pastikan volume sudah dibuat sebelum di-mount:
   ```powershell
   docker volume create <nama_volume>
   ```
2. Verifikasi volume terpasang pada container:
   ```powershell
   docker inspect <nama_container> | grep -A 10 Mounts
   ```
3. Pastikan source dan target path pada `-v` atau `--mount` sudah benar.

### Issue: Container Not Running After Volume Mount

**Gejala:** Container exit segera setelah dijalankan dengan volume mount.
**Penyebab:** Permission error pada direktori volume, atau entrypoint container mencoba mengakses path yang tidak bisa ditulis.
**Penyelesaian:**
1. Cek log container:
   ```powershell
   docker logs <nama_container>
   ```
2. Pastikan owner direktori volume di host dapat diakses oleh user di container.







