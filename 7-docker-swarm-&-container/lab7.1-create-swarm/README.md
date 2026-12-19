# Lab 7.1 - Create Swarm
> Execute in Node01


#### 1. Initialization Docker Swarm
```powershell
docker swarm init --advertise-addr 10.7.7.10
```

![init docker swarm](../../images/7/lab7.1/docker_swarm_init.png)


`docker swarm init`: Mengaktifkan mode Swarm di node saat ini (Node01), menjadikannya manager node (sehingga perintah seperti docker service create bisa dijalankan), dan menghasilkan join token untuk worker atau manager tambahan.

`--advertise-addr 10.7.7.10`: Menentukan IP spesifik yang diiklankan ke anggota cluster sebagai alamat kontrol & trafik Swarm—penting jika node memiliki lebih dari satu network interface (misalnya jaringan internal lab 10.7.7.x, NAT, atau Docker bridge).


> Execute in Node02

#### 2. Copy command docker join
```powershell
docker swarm join --token [TOKEN] 10.7.7.10:2377
```
> To add a worker to this swarm, run the following command:
```powershell
docker swarm join --token SWMTKN-1-5ahaog8a8z1p68puqiqwnap3ksxevdowp96s9rdtqk00bo95v8-8iqi6lnroaj61wt05y0sw221r 10.7.7.10:2377
```
![node2 join swarm](../../images/7/lab7.1/node2_join_swarm.png)

> Execute in Node01

#### 3. Check if node02 already join

```powershell
docker node ls
```
![check node ls](../../images/7/lab7.1/docker_node_ls.png)
 > Node1 as manager/leader, Node2 as worker 


---
# Troubleshooting

## Error ketika init swarm
![error](../../images/7/lab7.1/docker_swarm_error.png)
> Error context deadline exceeded saat menjalankan docker swarm leave --force berarti perintah Docker CLI kehabisan waktu saat menunggu daemon Docker menyelesaikan proses keluar dari Swarm (biasanya karena control plane Raft/Swarm macet, unmount jaringan overlay/volume tersangkut, atau daemon Docker sendiri sedang hang).

1.  Periksa service, task, dan network overlay yang masih menggantung
![error](../../images/7/lab7.1/check_service_network.png)
dalam network overlay masih dipakai scope swarm dengan nama network `ingress`

    > Di Docker Swarm, ingress network adalah jaringan overlay   
bawaan yang menjalankan routing mesh—memungkinkan setiap node di cluster menerima koneksi pada port yang dipublikasikan untuk sebuah service, lalu meneruskannya ke container yang aktif (meski container tersebut tidak berjalan di node yang sama)

2. Cek status daemon Docker dan log error Swarm
![error](../../images/7/lab7.1/systemctl_status_docker.png)
![error](../../images/7/lab7.1/journalctl_docker.png)


3. Restart daemon Docker lalu coba lepas Swarm lagi
![error](../../images/7/lab7.1/check_service_network.png)
