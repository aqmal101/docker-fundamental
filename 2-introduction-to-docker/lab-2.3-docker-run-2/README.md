# LAB 2.3 : Docker Run Part 2

## Practice 3

<details>
<summary><h3 style="display: inline;">1. Running Image Expose to Port 8080 and 8081</h2></summary>


`$ docker run -d --name nginx1 -p 8080:80 registry.adinusa.id/btacademy/nginx:latest
`

`$ docker run -d --name nginx2 -p 8081:80 registry.adinusa.id/btacademy/nginx:latest
`


<p align="left">
    <img src="../../images/2/lab2.3/run_8080_8081.png" width="100%" alt="Search Redis" />
</p>

</details>

<details>
<summary><h3 style="display: inline;">2. Check Nginx Output on Container</h2></summary>

run `curl localhost:8080` and `curl localhost:8081`


<p align="left">
    <img src="../../images/2/lab2.3/curl_8080_8081.png" width="100%" alt="Search Redis" />
</p>
</details>


<details>
<summary><h3 style="display: inline;">3. Accessing Container</h2></summary>

run `docker exec -it nginx2 /bin/bash`


<p align="left">
    <img src="../../images/2/lab2.3/curl_8080_8081.png" width="100%" alt="Search Redis" />
</p>

`docker exec` : Menjalankan perintah baru di dalam container yang sudah berjalan (berbeda dengan docker run yang membuat container baru).

`-i (interactive)` : Menjaga standard input (stdin) tetap terbuka agar Anda bisa mengetik perintah ke dalam shell.

`-t (tty)` : Mengalokasikan pseudo-TTY sehingga tampilan prompt terminal, cursor, dan keluaran interaktif berjalan rapi. (Umumnya digabung menjadi -it).

`nginx2` : Nama container target yang sedang aktif.

`/bin/bash` : Program shell yang dijalankan di dalam container untuk menerima perintah Anda.

</details>

<details>
<summary><h3 style="display: inline;">4. Update and Install Editor on the Container</h2></summary>

root@87a62505c715:/# `apt-get update -y && apt-get install nano -y`

[USER]@[CONTAINER_ID]:/#

</details>


<details>
<summary><h3 style="display: inline;">5. Edit index.html and Move index.html to Default Directory Nginx</h2></summary>


create file with run `nano index.html`

insert text inside `index.html`

move file to default nginx documentation root location `mv index.html /usr/share/nginx/html`


<p align="left">
    <img src="../../images/2/lab2.3/mv_index_to_root.png" width="100%" alt="Search Redis" />
</p>

</details>

<details>
<summary><h3 style="display: inline;">6. Restart Nginx Service and Rerun the Container</h2></summary>

REMEMBER TO RUN `service nginx restart` INSIDE CONTAINER, because nginx is exist in docker container not host (VM)

then run `docker start nginx2` to rerun container


<p align="left">
    <img src="../../images/2/lab2.3/restart_rerun.png" width="100%" alt="Search Redis" />
</p>

</details>

### 7. Check nginx output on containers.

```
$ curl localhost:8080      #nginx1
$ curl localhost:8081      #nginx2
```

<p align="left">
    <img src="../../images/2/lab2.3/curl_8080_8081_2.png" width="100%" alt="Search Redis" />
</p>

_second output had diverent output because service `nginx2` is deployed with new `index.html` file_


### 8. Display a description of the container <container_name>.

```
$ docker inspect nginx1
$ docker inspect nginx2
```


### 9. Display the log content in the container.

```
$ docker logs nginx1
$ docker logs nginx2
```

### 10. Displays the live resources used in the container.

```
$ docker stats nginx1
$ docker stats nginx2
```

### 11. Displays running process in the container.

```
$ docker top nginx1
$ docker top nginx2
```

---
## Practice 04


<details>
<summary><h3 style="display: inline;">1. Pull Image Ubuntu form Harbor, Run and Exit</h2></summary>

<p align="left">
    <img src="../../images/2/lab2.3/pull_run_exit.png" width="100%" alt="Search Redis" />
</p>

</details>

<details>
<summary><h3 style="display: inline;">2. Run the ubuntu container and delete it when exiting the container</h2></summary>

_docker automatically delete it when user exit the container_

<p align="left">
    <img src="../../images/2/lab2.3/run_auto_delete.png" width="100%" alt="Search Redis" />
</p>

</details>

