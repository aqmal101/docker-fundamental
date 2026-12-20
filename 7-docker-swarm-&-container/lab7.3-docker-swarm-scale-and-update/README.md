
# Lab 7.3 - Docker Swarm Scale and Update

> Execute in Node01

#### 1. Create Service Nginx with 3 replica
```powershell
docker service create --name web2 --replicas 3 -p 80:80 registry.adinusa.id/btacademy/nginx:latest
```
![image](../../images/7/lab7.3/service_3_replicas.png)

#### 2. We can change the replica of the service
```powershell
docker service scale web2=1
```
![image](../../images/7/lab7.3/sevice_scale_1.png)


#### 3. check if replica already change
```powershell
docker service ls
docker service ps web2
```
![image](../../images/7/lab7.3/service_ls.png)


#### 4. Docker swarm can rolling update the service
```powershell
docker service update --image sistyo/myweb web2
docker service inspect --pretty web2
```
![image](../../images/7/lab7.3/service_inspect_web2.png)


- `docker service update`: Mengubah konfigurasi service Swarm yang sudah ada (harus dijalankan di manager node Swarm).

- `--image sistyo/myweb`: Menentukan image baru pengganti image lama untuk seluruh replika/task pada service tersebut (tanpa tag eksplisit, Docker mengarah ke :latest di registry default).

- `web2`: Nama service target yang diperbarui (sejalan dengan service web2 pada latihan Swarm Anda sebelumnya).