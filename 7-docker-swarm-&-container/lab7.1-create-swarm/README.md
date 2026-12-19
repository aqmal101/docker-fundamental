# Lab 7.1 - Create Swarm
> Execute in Node01


#### 1. Initialization Docker Swarm
```powershell
docker swarm init --advertise-addr 10.7.7.10
```

`docker swarm init`: Mengaktifkan mode Swarm di node saat ini (Node01), menjadikannya manager node (sehingga perintah seperti docker service create bisa dijalankan), dan menghasilkan join token untuk worker atau manager tambahan.

`--advertise-addr 10.7.7.10`: Menentukan IP spesifik yang diiklankan ke anggota cluster sebagai alamat kontrol & trafik Swarm—penting jika node memiliki lebih dari satu network interface (misalnya jaringan internal lab 10.7.7.x, NAT, atau Docker bridge).

> Execute in Node02

#### 2. Copy command docker join
```powershell
docker swarm join --token [TOKEN] 10.7.7.10:2377
```


> Execute in Node01

#### 3. Check if node02 already join

```powershell
docker node ls
```