# Lab 3.5: Default Bridge Network

> Execute in Node01

#### 1. Display a list of networks on the current docker network.

```powershell
$ sudo docker network ls
```

![Display List Network](../../images/3/lab3.5/list_network.png)

#### 2. Run 2 alpine container running ash shell.

```powershell
$ docker run -dit --name alpine1 registry.adinusa.id/btacademy/alpine ash
$ docker run -dit --name alpine2 registry.adinusa.id/btacademy/alpine ash
$ docker container ls
```

- `ash` : Perintah utama yang dijalankan di dalam container (menggantikan perintah default image jika ada), yaitu shell ash yang ringan pada Alpine Linux.

![Run 2 Alpine Containers](../../images/3/lab3.5/run_2_alpine.png)

#### 3. Create a new docker network and attach it to the alpine1 container.

```powershell
$ docker network create --driver bridge bridge1
$ docker network connect bridge1 alpine1
```

![Create and Connect Network bridge1](../../images/3/lab3.5/create_connect_network.png)

#### 4. Check the IP address of the alpine2 container.

```powershell
$ docker inspect alpine2  | jq -r '.[].NetworkSettings.Networks.bridge.IPAddress'
```

![Display IP Address of alpine2](../../images/3/lab3.5/ip_alpine2.png)

- `jq`: Program pemroses JSON.

- `-r` (raw output): Menghilangkan tanda kutip ganda ("...") pada hasil string dan mengubah karakter escape (seperti \n) menjadi baris baru.

#### 5. Access to alpine1 container.

```powershell
$ docker exec -it alpine1 sh
```

![Access alpine1 Container](../../images/3/lab3.5/access_alpine1.png)

#### 6. Display the IP address of container alpine1.

```powershell
ip add
```

![List IP Address of alpine1](../../images/3/lab3.5/ip_add_alpine1.png)

#### 7. Ping test to the internet on container alpine1 (Success).

```powershell
ping -c 3 8.8.8.8
```

![Ping Test to Internet 8.8.8.8](../../images/3/lab3.5/alpine1_ping_internet.png)

#### 8. Ping test to IP Address of alpine2 container (Success).

```powershell
ping -c 3 172.17.0.7
```

![Ping Test to IP Address of alpine2](../../images/3/lab3.5/alpine1_ping_alpine2_ip.png)

#### 9. Ping test to name of alpine2 container (failed).

```powershell
ping -c 3 alpine2
```

![Ping Test to alpine2 by Name (Failed)](../../images/3/lab3.5/alpine1_ping_alpine2_name.png)

- Jaringan bridge bawaan (`default bridge`) tidak menerjemahkan nama container ke IP: Pada jaringan bridge bawaan Docker, komunikasi antar-IP bisa berjalan jika routing & iptables aktif, tetapi DNS internal Docker tidak otomatis mendaftarkan nama container pada default bridge (kecuali menggunakan opsi `--link` yang sudah usang/lama).

- Resolusi nama otomatis hanya ada di user-defined bridge network: Jika Anda membuat jaringan sendiri (misalnya `docker network create ...`) dan menghubungkan `alpine1` serta `alpine2` ke jaringan yang sama, Docker menjalankan DNS internal sehingga `alpine1` bisa memanggil `alpine2` lewat nama container-nya.

Exit from container alpine1 CTRL + D.

#### 10. Add network bridge1 to container alpine2.

```powershell
$ docker network connect bridge1 alpine2
```

![Connect bridge1 Network to alpine2](../../images/3/lab3.5/connect_bridge_alpine2.png)

#### 11. Access to alpine1 container.

```powershell
$ docker exec -it alpine1 sh
```

#### 12. Ping test using domain (success).

```powershell
ping -c 3 alpine2
```

![Ping Test to alpine2 by Name (Success)](../../images/3/lab3.5/alpine1_ping_alpine2_name_after.png)

Exit from container alpine1 Press Ctrl+D.
