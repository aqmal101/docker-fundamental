# LAB 2.3 : Docker Run Part 3

## Practice 5

<details>
<summary><h3 style="display: inline;">1. Running mysql container with additional parameter and pull phpmyadmin from registry </h3></summary>


add `-e MYSQL_ROOT_PASSWORD=RAHASIA` to set environment variable MYSQL_ROOT_PASSWORD with value **RAHASIA** in container.

add `-e MYSQL_DATABASE=latihan05` to set environment variable MYSQL_DATABASE with value **latihan05**, so database with that value automatically created.

<p align="left">
    <img src="../../images/2/lab2.4/run_mysql_phpmyadmin.png" width="100%" alt="Search Redis" />
</p>

</details>

<details>
<summary><h3 style="display: inline;">2. Running phpmyadmin container and connect it with mysql container </h3></summary>


add `--link my-mysql:db` to link container **my-phpmyadmin** and container **my-mysql** , regist host named `db` in file `/etc/hosts` owned by my-phpmyadmin


<p align="left">
    <img src="../../images/2/lab2.4/run_mysql_phpmyadmin.png" width="100%" alt="Search Redis" />
</p>

</details>

<details>
<summary><h3 style="display: inline;">3. Test Browsing </h3></summary>


open in browser http://10.10.10.11:8090 login with user: `root` dan password: `RAHASIA`


<p align="left">
    <img src="../../images/2/lab2.4/open_phpmyadmin.png" width="100%" alt="Search Redis" />
</p>

</details>

---
## Practice 6

<details>
<summary><h3 style="display: inline;">1. Run Container with names ubuntu1 & ubuntu2 and displays</h3></summary>

```
$ docker run -dit --name ubuntu1 registry.adinusa.id/btacademy/ubuntu
$ docker run -dit --name ubuntu2 registry.adinusa.id/btacademy/ubuntu
```


<p align="left">
    <img src="../../images/2/lab2.4/ubuntu1_ubuntu2.png" width="100%" alt="Search Redis" />
</p>

</details>

<details>
<summary><h3 style="display: inline;">2. Pause Container ubuntu and displays</h3></summary>

```
$ docker pause ubuntu1
$ docker pause ubuntu2
```


<p align="left">
    <img src="../../images/2/lab2.4/ubuntu1_ubuntu2_pause.png" width="100%" alt="Search Redis" />
</p>

</details>

<details>
<summary><h3 style="display: inline;">3. Check resource usage when the ubuntu container is paused and unpause ubuntu1</h3></summary>

```
$ docker stats ubuntu1
$ docker stats ubuntu2
```


<p align="left">
    <img src="../../images/2/lab2.4/ubuntu1_stats.png" width="100%" alt="Search Redis" />
</p>
<p align="left">
    <img src="../../images/2/lab2.4/ubuntu2_stats.png" width="100%" alt="Search Redis" />
</p>
<p align="left">
    <img src="../../images/2/lab2.4/ubuntu1_unpause.png" width="100%" alt="Search Redis" />
</p>

</details>


---
## Practice 7

<details>
<summary><h3 style="display: inline;">1. Create database container with limited specifications</h3></summary>

<p align="left">
    <img src="../../images/2/lab2.4/run_mariadb.png" width="100%" alt="Search Redis" />
</p>

```
$ docker container run -d --name ch6_mariadb --memory 256m --cpu-shares 1024 --cap-drop net_raw \
 -e MYSQL_ROOT_PASSWORD=test registry.adinusa.id/btacademy/mariadb:5.5
```

`--memory 256m`: Membatasi alokasi memori maksimum container sebesar 256 mebibyte (256m) melalui cgroup memori kernel Linux. Jika penggunaan RAM melampaui batas dan tidak tersedia ruang swap yang cukup, OOM killer dapat menghentikan proses di dalam container.

`--cpu-shares 1024`: Mengatur bobot alokasi CPU relatif (1024 adalah nilai standar/bawaan di Docker) melalui cgroup CPU. Nilai ini baru berpengaruh saat terjadi perebutan CPU antar-container di host yang sama—bukan batas keras persentase CPU.

`--cap-drop net_raw`: Menghapus Linux capability CAP_NET_RAW dari proses di dalam container. Tanpa net_raw, proses di dalam container tidak dapat membuat raw socket (seperti mengirim paket ICMP ping atau melakukan packet sniffing mentah), sehingga memperketat keamanan jaringan container.


</details>

<details>
<summary><h3 style="display: inline;">2. Create a wordpress container and connect it to the database container</h3></summary>

<p align="left">
    <img src="../../images/2/lab2.4/link_mariadb_wordpress.png" width="100%" alt="Search Redis" />
</p>

```
$ docker container run -d --name ch6_mariadb --memory 256m --cpu-shares 1024 --cap-drop net_raw \
 -e MYSQL_ROOT_PASSWORD=test registry.adinusa.id/btacademy/mariadb:5.5
```

`--memory 256m`: Membatasi alokasi memori maksimum container --memory 512m: Membatasi penggunaan memori maksimum container sebesar 512 mebibyte (512m) melalui cgroup memori kernel Linux.

--cpu-shares 512: Mengatur bobot alokasi CPU relatif sebesar 512 (setengah dari bobot standar 1024) melalui cgroup CPU, yang berpengaruh saat terjadi perebutan CPU antar-container di host yang sama.

--cap-drop net_raw: Menghapus Linux capability CAP_NET_RAW dari proses di dalam container, mencegah pembuatan raw socket (seperti ping/ICMP atau raw packet capture).

</details>


<details>
<summary><h3 style="display: inline;">3. Check logs, running process, and resource</h3></summary>

```
$ docker logs ch6_mariadb
$ docker logs ch6_wordpress
$ docker top ch6_mariadb
$ docker top ch6_wordpress
$ docker stats ch6_mariadb
$ docker stats ch6_wordpress
```


<p align="left">
    <img src="../../images/2/lab2.4/ubuntu1_ubuntu2.png" width="100%" alt="Search Redis" />
</p>

</details>



<details>
<summary><h3 style="display:inline">4. Test Browsing</h3></summary>

Open in browser http://10.10.10.11 then complete the installation

<p align="left">
    <img src="../../images/2/lab2.4/wordpress1.png" width="100%" alt="Search Redis" />
</p>
<p align="left">
    <img src="../../images/2/lab2.4/wordpress2.png" width="100%" alt="Search Redis" />
</p>
<p align="left">
    <img src="../../images/2/lab2.4/wordpress3.png" width="100%" alt="Search Redis" />
</p>

</details>
