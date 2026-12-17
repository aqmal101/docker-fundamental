# LAB 2.3 : Docker Run Part 2

## Practice 3

#### 1. Running Image Expose to Port 8080 and 8081

```powershell
$ docker run -d --name nginx1 -p 8080:80 registry.adinusa.id/btacademy/nginx:latest
```

```powershell
$ docker run -d --name nginx2 -p 8081:80 registry.adinusa.id/btacademy/nginx:latest
```

![Run Nginx on Port 8080 and 8081](../../images/2/lab2.3/run_8080_8081.png)

#### 2. Check Nginx Output on Container

run `curl localhost:8080` and `curl localhost:8081`

![Curl Nginx on Port 8080 and 8081](../../images/2/lab2.3/curl_8080_8081.png)

#### 3. Accessing Container

run `docker exec -it nginx2 /bin/bash`

![Access Container Nginx2](../../images/2/lab2.3/curl_8080_8081.png)

`docker exec` : Menjalankan perintah baru di dalam container yang sudah berjalan (berbeda dengan docker run yang membuat container baru).

`-i (interactive)` : Menjaga standard input (stdin) tetap terbuka agar Anda bisa mengetik perintah ke dalam shell.

`-t (tty)` : Mengalokasikan pseudo-TTY sehingga tampilan prompt terminal, cursor, dan keluaran interaktif berjalan rapi. (Umumnya digabung menjadi -it).

`nginx2` : Nama container target yang sedang aktif.

`/bin/bash` : Program shell yang dijalankan di dalam container untuk menerima perintah Anda.

#### 4. Update and Install Editor on the Container

root@87a62505c715:/# `apt-get update -y && apt-get install nano -y`

[USER]@[CONTAINER_ID]:/#

#### 5. Edit index.html and Move index.html to Default Directory Nginx

create file with run `nano index.html`

insert text inside `index.html`

move file to default nginx documentation root location `mv index.html /usr/share/nginx/html`

![Move index.html to Nginx Root](../../images/2/lab2.3/mv_index_to_root.png)

#### 6. Restart Nginx Service and Rerun the Container

REMEMBER TO RUN `service nginx restart` INSIDE CONTAINER, because nginx is exist in docker container not host (VM)

then run `docker start nginx2` to rerun container

![Restart Nginx and Rerun Container](../../images/2/lab2.3/restart_rerun.png)

#### 7. Check nginx output on containers.

```powershell
$ curl localhost:8080      #nginx1
$ curl localhost:8081      #nginx2
```

![Curl Nginx Output After Change](../../images/2/lab2.3/curl_8080_8081_2.png)

_second output had diverent output because service `nginx2` is deployed with new `index.html` file_

#### 8. Display a description of the container <container_name>.

```powershell
$ docker inspect nginx1
$ docker inspect nginx2
```

#### 9. Display the log content in the container.

```powershell
$ docker logs nginx1
$ docker logs nginx2
```

#### 10. Displays the live resources used in the container.

```powershell
$ docker stats nginx1
$ docker stats nginx2
```

#### 11. Displays running process in the container.

```powershell
$ docker top nginx1
$ docker top nginx2
```

## Practice 04

#### 1. Pull Image Ubuntu form Harbor, Run and Exit

![Pull Run Exit Ubuntu](../../images/2/lab2.3/pull_run_exit.png)

#### 2. Run the ubuntu container and delete it when exiting the container

_docker automatically delete it when user exit the container_

![Run Auto Delete Ubuntu](../../images/2/lab2.3/run_auto_delete.png)
