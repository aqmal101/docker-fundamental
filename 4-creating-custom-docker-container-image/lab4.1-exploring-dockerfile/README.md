# Lab 4.1: Exploring Dockerfile

## Introduction
> Execute in Node01

## Dockerfile (practice 01)

#### 1. Clone repository for training.

```powershell
$ git clone https://github.com/spkane/docker-node-hello.git \ 
--config core.autocrlf=input latihan01
```

`--config core.autocrlf=input`: Mengatur konfigurasi Git core.autocrlf menjadi input hanya untuk repositori yang baru di-clone ini (bukan global).

> Nilai input berarti saat file di-commit ke Git, karakter baris baru Windows (CRLF) akan diubah otomatis menjadi Unix/Linux (LF), sedangkan saat checkout (mengambil file ke folder kerja) dibiarkan apa adanya (LF tetap LF). Ini umum dipakai agar skrip/konfigurasi di lingkungan Linux atau container Docker tidak bermasalah karena karakter \r (CRLF).

`latihan01`: Nama folder tujuan di komputer lokal tempat hasil clone disimpan (jika tidak ditulis, Git akan membuat folder sesuai nama repositori, yaitu docker-node-hello).

1. Masalah Utamanya: Cara "Enter" yang Berbeda
Setiap kali kita menekan Enter di sebuah file kode, komputer sebenarnya menyisipkan karakter tak terlihat di akhir baris untuk menandakan "pindah ke baris bawah". Masalahnya, sistem operasi punya cara yang beda:

- Windows memakai 2 karakter: CRLF (\r\n — Carriage Return + Line Feed).

- Linux & macOS (termasuk Docker) hanya memakai 1 karakter: LF (\n — Line Feed).

Kalau sebuah skrip/kode yang dibuat untuk Linux/Docker punya karakter \r dari Windows, Docker atau Linux sering menganggap \r itu sebagai perintah aneh dan akhirnya error saat dijalankan.

2. Apa Fungsi --config core.autocrlf=input?
Arti dari perintah itu adalah: "Simpan pengaturan ini khusus untuk folder latihan01 saja, jangan ubah pengaturan Git di seluruh komputer saya. "Sedangkan nilai input artinya adalah aturan satu arah:

- Saat kamu mengambil/mengunduh kode dari GitHub (git clone atau git pull): Git tidak mengubah apa-apa. Biarkan baris barunya apa adanya (LF tetap LF).

- Saat kamu menyimpan/mengirim perubahan kode (git commit): Kalau secara tidak sengaja ada baris baru ala Windows (CRLF) di kode yang kamu edit, Git akan otomatis membersihkannya menjadi LF sebelum disimpan.

#### 2. Enter the directory.

```powershell
$ cd latihan01
```

#### 3. Create an image of the previous repository and name it node-exercise01.


```powershell
$ docker build -t node-latihan01 . # <--- recent directory
```
![docker build](../../images/4/lab4.1/docker_run_update.png)

- `docker build`: Perintah utama Docker untuk merakit image berdasarkan instruksi di dalam Dockerfile.

- `-t docker-whale`: Opsi -t (tag) untuk memberi nama pada image yang dihasilkan menjadi docker-whale (secara otomatis juga diberi tag latest, yaitu docker-whale:latest, jika tidak ditulis versi khusus).

- `.` : Menunjukkan build context—yaitu folder saat ini tempat Docker mencari Dockerfile serta menyalin file proyek yang dibutuhkan ke dalam proses build.

- `--no-cache` : Untuk menjalankan ulang dan mengunduh daftar paket terbaru tanpa memakai cache.

> There is error build

#### 4. Run the container with the previously created image and expose the port to 8080.


```powershell
$ docker run -d --rm --name node-latihan01 -p 8080:8080 node-latihan01
```
- `--rm`: Menghapus container secara otomatis ketika proses utamanya berhenti atau dihentikan (docker stop), agar tidak menumpuk container mati (Exited).

![docker run with --rm](../../images/4/lab4.1/docker_run_rm.png)


#### 5. Try access container.

```powershell
curl localhost:8080
```

![curl test](../../images/4/lab4.1/curl.png)

---

## Dockerfile (practice 02)

#### 1. Create latihan02 directory.


```powershell
$ cd $HOME
$ mkdir latihan02
$ cd latihan02
```


#### 2. Create Dockerfile as below.

```powershell
$ vim Dockerfile
...
# Use whalesay image as a base image
FROM registry.adinusa.id/btacademy/whalesay:latest

# Install fortunes
RUN apt -y update && apt install -y fortunes

# Execute command
CMD /usr/games/fortune -a | cowsay
...

```

![create Dockerfile](../../images/4/lab4.1/create_dockerfile.png)

- `/usr/games/fortune -a`: Mengambil satu kutipan/kata mutiara acak (-a mencakup seluruh database fortune, termasuk yang bersifat offensive/kasar jika ada).

- `|`: Pipe, menyalurkan output teks kutipan tadi sebagai input ke perintah berikutnya.

- `cowsay`: Menampilkan teks tersebut di dalam balon ucapan karakter ASCII (pada image whalesay, binary cowsay biasanya sudah dikaitkan/disesuaikan untuk menampilkan paus).

#### 3. Create image From Dockerfile.

```powershell
$ docker build -t docker-whale . # <--- recent directory
```
![build image](../../images/4/lab4.1/docker_build.png)


#### 4. Display the image that has been created.

```powershell
$ docker image ls
```
![list image](../../images/4/lab4.1/docker_image_ls.png)


#### 5. Test run the image.

```powershell
$ docker run docker-whale
```
![run docker whale](../../images/4/lab4.1/docker_run_whale.png)


#### 6. Display the container.


```powershell
$ docker ps
$ docker container ls -a
```
![container ls](../../images/4/lab4.1/docker_container_ls.png)

## Troubleshoot

![docker build error](../../images/4/lab4.1/docker_error.png)

> Error ini terjadi karena proses apt-get install supervisor di dalam container Debian bullseye (bawaan node:18.13.0) gagal mengunduh paket python3-pkg-resources versi lama (404 Not Found), sering kali diperparah karena langkah apt-get update sebelumnya memakai cache Docker sehingga daftar paketnya sudah usang.

1.  Hal pertama yang paling tepat dilakukan adalah mengulang docker build tanpa cache (--no-cache) agar apt-get update mengambil indeks paket terbaru sebelum menginstal supervisor.

![attemp troubleshoot 1 --no-cache](../../images/4/lab4.1/troubleshoot_no_cache.png)

> error masih belum fix

> Setelah `--no-cache` tetap gagal dengan 404 Not Found pada [http://deb.debian.org/debian-security](http://deb.debian.org/debian-security) bullseye-security/main amd64 python3-pkg-resources all 52.0.0-4+deb11u2, penyebabnya adalah mirror keamanan (deb.debian.org/debian-security) sudah menggeser versi paket .deb lama pada Debian bullseye (11), sedangkan daftar paket apt masih menunjuk ke nama file versi lama tersebut.

2. Solusi latihan ini adalah mengubah baris `FROM docker.io/node:18.13.0` di `Dockerfile` ke tag image yang lebih baru (misalnya `FROM docker.io/node:18-bullseye` atau `FROM docker.io/node:20-bullseye`) lalu membangun ulang image-nya.

> Mengganti tag ke node:20-bullseye masih memakai basis Debian 11 (bullseye), sehingga mirror keamanan bullseye-security tetap mengembalikan 404 Not Found untuk file .deb lama python3-pkg-resources_52.0.0-4+deb11u2_all.deb.

3. Selanjutnya adalah mengganti basis image ke Debian yang lebih baru (bookworm), misalnya `FROM docker.io/node:20-bookworm` atau `FROM docker.io/node:20`, lalu membangun ulang image dengan docker build.

```powershell
# Originally forked from: git@github.com:gasi/docker-node-hello.git

# FROM docker.io/node:18.13.0 [DEPRECATED CACHE]
# FROM docker.io/node:20-bullseye [DEPRECATED]
FROM docker.io/node:20-bookworm

ARG email="anna@example.com"
LABEL "maintainer"=$email
LABEL "rating"="Five Stars" "class"="First Class"

USER root

ENV AP /data/app
ENV SCPATH /etc/supervisor/conf.d

RUN apt-get -y update

# The daemons
RUN apt-get -y install supervisor
RUN mkdir -p /var/log/supervisor

# Supervisor Configuration
COPY ./supervisord/conf.d/* $SCPATH/

# Application Code
COPY *.js* $AP/

WORKDIR $AP

RUN npm install

CMD ["supervisord", "-n"]
```