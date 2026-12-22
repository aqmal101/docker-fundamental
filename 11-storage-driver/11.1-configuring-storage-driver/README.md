# Lab 11.1 - Configuring Storage Driver
> Execute in Node01

#### 1. Edit file daemon.json.
```powershell
$ sudo vim /etc/docker/daemon.json
```
```powershell
{
  "storage-driver": "vfs"
}
```
![image](../../images/11/lab11.1/edit_daemon.json.png)

#### 2. Restart service docker.
```powershell
$ sudo service docker restart
```
![image](../../images/11/lab11.1/docker_restart.png)

#### 3. Check the docker info.
```powershell
$ docker info
```
![image](../../images/11/lab11.1/docker_info.png)

#### 4. Check with docker pull.
```powershell
$ docker pull registry.adinusa.id/btacademy/ubuntu
```
![image](../../images/11/lab11.1/pull_ubuntu.png)

#### 5. Check the docker directory.
```powershell
$ sudo ls -al /var/lib/docker/vfs/dir/
$ sudo du -sh /var/lib/docker/vfs/dir/
```
![image](../../images/11/lab11.1/sudo_du_ls.png)

--- 
# Practice Overview

#### 1. Fungsi storage driver `vfs`
Docker menggunakan storage driver untuk mengelola lapisan filesystem (filesystem layers) pada image dan container.

Secara umum, `vfs` bekerja dengan cara menyalin seluruh isi layer induk ketika membuat layer baru (deep copy), bukan menggunakan mekanisme berbagi layer seperti overlay2.

#### 2. Kelebihan Penggunaan `vfs`
- Kompatibilitas: berguna ketika storage driver lain tidak didukung oleh filesystem atau lingkungan tertentu.
- Kesederhanaan: tidak bergantung pada fitur copy-on-write dari filesystem host.
- Testing dan debugging: perilakunya relatif sederhana sehingga berguna untuk pengujian.

#### 2. Kekurangan Penggunaan `vfs`
- Penggunaan disk	Tinggi
- Performa	Cenderung lebih lambat
- Tidak mendukung Copy-on-write

