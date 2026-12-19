# Lab 3.3: Mount Volume with Read-only Mode

> Execute in Node01

#### 1. Create docker volume

```powershell
docker volume create my-vol
```

#### 2. Display list docker volume.

```powershell
docker volume ls
```

#### 3. Display docker volume details.

```powershell
docker volume inspect my-vol
```

![Create Volume my-vol](../../images/3/lab3.3/create_vol.png)

#### 4. Running the container with volume read and write access.

```powershell
docker run -d --name=nginx-rwvol -v my-vol:/usr/share/nginx/html -p 4005:80 registry.adinusa.id/btacademy/nginx:latest
```

![Run Container with Read-Write Volume](../../images/3/lab3.3/run_container_vol.png)

- `--name=nginx-rwvol` : Memberi nama nginx-rwvol pada container (nama rwvol menggambarkan read-write volume).

- `-v my-vol:/usr/share/nginx/html` : Memasang volume Docker bernama my-vol ke direktori /usr/share/nginx/html di dalam container (direktori default document root Nginx untuk menyajikan file HTML statis). Jika my-vol belum ada, Docker akan membuatnya otomatis; tanpa :ro, aksesnya bersifat read-write.

- `-p 4005:80` : Memetakan port 4005 pada host ke port 80 di dalam container, sehingga Nginx dapat diakses lewat port 4005 host tanpa bentrok dengan port 80 host.

> Akses read+write (rw) berasal dari bagian -v my-vol:/usr/share/nginx/html yang tidak menambahkan opsi :ro (read-only).

#### 5. Display the IP Address of the container.

```powershell
docker inspect nginx-rwvol | jq -r '.[].NetworkSettings.Networks.bridge.IPAddress'
```

![Display IP Address of nginx-rwvol](../../images/3/lab3.3/inspect_ip_vol.png)

- `jq`: Program pemroses JSON.

- `-r` (raw output): Menghilangkan tanda kutip ganda ("...") pada hasil string dan mengubah karakter escape (seperti \n) menjadi baris baru.

#### 6. Test browsing to IP Address of the container.

```powershell
curl http://172.17.X.X
```

![Test Curl Before Volume Content](../../images/3/lab3.3/test_curl_before.png)

#### 7. Create index.html file and move it to the source volume directory.

```powershell
$ sudo echo "This is from my-vol source directory" > index.html
$ sudo mv index.html /var/lib/docker/volumes/my-vol/_data
```

![Create and Move index.html to Volume](../../images/3/lab3.3/create_move_html.png)

#### 8. Test browsing to IP Address of the container.

```powershell
curl http://172.17.X.X
```

![Test Curl After Volume Content](../../images/3/lab3.3/test_curl_after.png)

#### 9. Running container with volume read-only access.

```powershell
docker run -d --name=nginx-rovol -v my-vol:/usr/share/nginx/html:ro registry.adinusa.id/btacademy/nginx:latest
```
- `:ro`= merubah mount mode jadi RO (Read Only)

#### 10. View the nginx-rovol container details and pay attention to the Mode in Mounts section.

```powershell
docker inspect nginx-rovol | jq '.[].Mounts'
```

![View Read-Only Volume Mount Mode](../../images/3/lab3.3/create_ro_vol.png)
