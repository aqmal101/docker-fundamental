# Lab 7.4 - Install Portainer and Configuration

> Execute in Node01

#### 1. Install Portainer In Node01
```powershell
$ docker volume create portainer_data
$ docker run -d -p 8000:8000 -p 9000:9000 --name portainer --restart=always \
-v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce:latest
```

![create volume](../../images/7/lab7.4/create_volume.png)

![run portainer](../../images/7/lab7.4/run_portainer.png)

- `docker run`: Membuat dan menjalankan container baru dari image.

- `-d (detached)`: Menjalankan container di latar belakang agar terminal tetap bebas.

- `-p 8000:8000 -p 9000:9000`: Memetakan port host ke port container (host:container)—port 8000 untuk tunnel TCP/Edge Agent dan port 9000 untuk akses UI/API (seperti yang dibahas pada pertanyaan sebelumnya).

- `--name portainer`: Memberi nama container menjadi portainer agar mudah dipanggil (docker logs portainer, docker restart portainer, dll.).

- `--restart=always`: Meminta Docker menyalakan ulang container secara otomatis jika berhenti atau saat daemon/mesin boot ulang.

- `-v /var/run/docker.sock:/var/run/docker.sock`: Bind mount soket Docker milik host ke dalam container, sehingga Portainer bisa mengontrol container, image, volume, dan network di host.

- `-v portainer_data:/data`: Menghubungkan volume portainer_data ke direktori /data di dalam container tempat Portainer menyimpan datanya.

- `portainer/portainer-ce:latest`: Image resmi Portainer Community Edition dengan tag latest.

#### 2. Access Portainer Dashboard

a. Open browser and access 10.10.10.11:9000
b. Create New Installation

> [DEMO ONLY]  
un: **aqmal101**
pw: **adinusa1234567**

> get setup token with **`docker logs portainer`**

![run portainer](../../images/7/lab7.4/portainer_new_install.png)


#### 3. Connect Portainer Agent Node02 to Portainer Dashboard

- Click menu Environments -> Add environmets
![add env](../../images/7/lab7.4/add_env.png)
- Select Docker Swarm -> Start Wizard
![start wizard to connect docker swarm](../../images/7/lab7.4/connect_docker_swarm.png)
- Select Agent -> Copy command to run in node01
![copy command](../../images/7/lab7.4/connect_agent.png)
![run copied command agent](../../images/7/lab7.4/docker_network_create.png)


#### 4. Back to portainer Dashboard

- Fill The NAME Column with hostname node02 pod-username-node02
- Fill The Environment URL with ip address node02 10.7.7.20:9001
- Click Connect
![fill name and url ip](../../images/7/lab7.4/set_name_env.png)


#### 5. To ensure node02 successfully connected, back to menu Home You Will See another Another Environment has added
![success](../../images/7/lab7.4/node2_connected.png)
![success](../../images/7/lab7.4/node2_successfully_connected.png)