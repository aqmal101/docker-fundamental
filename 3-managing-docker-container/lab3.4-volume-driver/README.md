# Lab 3.4: Volume Driver

> Execute in Node02

> Note: If there is a [username], change it to your username. If there is [X] in the IP is the attendance number.

#### 1. Create directory /share and Create index.html.

```powershell
$ sudo mkdir /share
$ sudo chmod 777 /share
$ echo "Hello Adinusa!" > /share/index.html
```
- `chmod 777` = merubah hak akses direktori jadi semua (owner, group, other) bisa create, read, execute (`-rwxrwxrwx`) 

![Create Directory /share](../../images/3/lab3.4/create_dir.png)

> Execute in Node01

#### 2. Instal plugin sshfs and set plugin sshfs.

```powershell
$ docker plugin install --grant-all-permissions vieux/sshfs
# Mengunduh dan menginstal plugin volume vieux/sshfs dari Docker Hub. Opsi --grant-all-permissions menyetujui seluruh izin/hak akses yang diminta plugin secara otomatis (seperti akses mount, jaringan, dan privilege tertentu yang diperlukan plugin).

$ docker plugin ls
$ docker plugin disable [PLUGIN ID]

$ docker plugin set vieux/sshfs sshkey.source=/home/student/.ssh/
# docker plugin set vieux/sshfs sshkey.source=/home/student/.ssh/ : Mengatur opsi konfigurasi sshkey.source pada plugin vieux/sshfs agar mengarah ke direktori kunci SSH /home/student/.ssh/ (tempat private key / known_hosts berada untuk autentikasi SSH).

$ docker plugin enable [PLUGIN ID]
$ docker plugin ls
```

> Note: Make Sure node01 can ssh passwordless to User student In node02

![Configure sshfs Plugin](../../images/3/lab3.4/set_plugin.png)

#### 3. Creating docker volume with driver sshfs.

```powershell
$ docker volume create --driver vieux/sshfs -o sshcmd=student@10.7.7.20:/share  -o allow_other sshvolume
```

![Create SSHFS Volume](../../images/3/lab3.4/create_vol.png)

- `docker volume create` : Membuat volume Docker baru tanpa harus langsung menjalankan container.

- `--driver vieux/sshfs` : Memilih volume plugin eksternal vieux/sshfs (bukan driver local bawaan Docker) agar penyimpanan volume di-mount lewat SSHFS.

- `-o sshcmd=student@10.7.7.20:/share` : Meneruskan opsi sshcmd ke driver SSHFS untuk menentukan target SSH (student@10.7.7.20) dan direktori jarak jauh yang di-mount (/share).

- `-o allow_other` : Meneruskan opsi FUSE/SSHFS allow_other agar pengguna/proses lain di luar pembuat mount (misalnya proses aplikasi/web server di dalam container atau user non-root) tetap diizinkan membaca/menulis ke mount tersebut, selama /etc/fuse.conf di host mengizinkan user_allow_other.

- `sshvolume` : Nama volume yang akan dibuat dan kemudian dapat dipanggil lewat -v sshvolume:/path/di/container atau --mount type=volume,src=sshvolume,target=/path/di/container.

#### 4. Test running container with the volume.

```powershell
$ docker run -d --name=nginxtest-sshfs -p 8090:80 -v sshvolume:/usr/share/nginx/html registry.adinusa.id/btacademy/nginx:latest
```

![Run Container with SSHFS Volume](../../images/3/lab3.4/run_container_with_vol.png)

- `-v sshvolume:/usr/share/nginx/html` : Memasang named volume sshvolume (dalam mode read-write secara default) ke /usr/share/nginx/html di dalam container agar konten statis Nginx berasal dari volume tersebut.

#### 5. Test browsing.

```powershell
$ docker ps
$ curl http://localhost:8090
```

![Test Browsing Nginx on Port 8090](../../images/3/lab3.4/curl.png)
