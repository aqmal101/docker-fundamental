
# Lab 7.2 - Deploy Service to Swarm

> Execute in Node01

#### 1. Create Service Nginx with 2 replica and expose port to 80

```powershell
docker service create --name web --replicas 2 -p 80:80 registry.adinusa.id/btacademy/nginx:latest
```
![image](../../images/7/lab7.2/service_2_replicas.png)

- `docker service create`: Membuat definisi service baru pada manager node Swarm (wajib dijalankan di node yang sudah aktif di Swarm, bukan inactive).

- `--name web`: Memberi nama layanan web agar mudah dipantau, di-scale, di-update, atau dihapus (docker service ps web, docker service scale web=4, docker service rm web).

- `--replicas 2`: Menentukan jumlah salinan task/container yang harus dijalankan secara paralel oleh Swarm (2 replika). Jika satu replika berhenti/crash, scheduler Swarm akan membuat penggantinya.

#### 2. Check Service Running Correctly in all node
```powershell
docker service ls
```
![image](../../images/7/lab7.2/service_ls.png)


#### 3. Test Browsing From node01 and node02
```powershell
curl http://10.7.7.10
curl http://10.7.7.20
```
![image](../../images/7/lab7.2/test_browse_node1_node2.png)


> Note: If the configuration is correct there will show nginx default page from node01 and node02


#### 4. To check information about the service
```powershell
docker service inspect --pretty web
```
![image](../../images/7/lab7.2/service_inspect_web.png)

#### 5. if we want to check where the service is running
```powershell
docker service ps web
```
![image](../../images/7/lab7.2/service_ps_web.png)

#### 6. Create container with limit cpu and limit Memory
```powershell
docker service create --name [username] --reserve-cpu 1 --limit-cpu 1 \
--reserve-memory  256mb --limit-memory 128mb registry.adinusa.id/btacademy/httpd:latest
```
![image](../../images/7/lab7.2/service_limit_memory.png)

- `--reserve-cpu 1`: Memesan/mengalokasikan minimal 1 vCPU per task di node tempatnya dijadwalkan (scheduler Swarm tidak akan menempatkan task di node yang tidak punya kapasitas CPU tersisa sebesar itu).

- `--limit-cpu 1`: Membatasi penggunaan CPU maksimum tiap task hingga 1 vCPU.

- `--reserve-memory 256mb`: Menetapkan soft reservation memori 256 MB per task (dijadikan acuan penjadwalan/prioritas saat host tertekan).

- `--limit-memory 128mb`: Membatasi penggunaan memori maksimum (hard limit) tiap task menjadi 128 MB.


#### 7. Check the container Spesification

```powershell
docker service inspect --pretty [username]
```
![image](../../images/7/lab7.2/service_inspect_aqmal101.png)