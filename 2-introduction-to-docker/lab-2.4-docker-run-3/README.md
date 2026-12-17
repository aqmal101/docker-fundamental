# LAB 2.4 : Docker Run Part 3

## Practice 5

#### 1. Running mysql container with additional parameter and pull phpmyadmin from registry

add `-e MYSQL_ROOT_PASSWORD=RAHASIA` to set environment variable MYSQL_ROOT_PASSWORD with value **RAHASIA** in container.

add `-e MYSQL_DATABASE=latihan05` to set environment variable MYSQL_DATABASE with value **latihan05**, so database with that value automatically created.

![Run MySQL and PhpMyAdmin](../../images/2/lab2.4/run_mysql_phpmyadmin.png)

#### 2. Running phpmyadmin container and connect it with mysql container

add `--link my-mysql:db` to link container **my-phpmyadmin** and container **my-mysql** , regist host named `db` in file `/etc/hosts` owned by my-phpmyadmin

![Connect PhpMyAdmin to MySQL](../../images/2/lab2.4/run_mysql_phpmyadmin.png)

#### 3. Test Browsing

open in browser http://10.10.10.11:8090 login with user: `root` dan password: `RAHASIA`

![Open PhpMyAdmin](../../images/2/lab2.4/open_phpmyadmin.png)

## Practice 6

#### 1. Run Container with names ubuntu1 & ubuntu2 and displays

```powershell
$ docker run -dit --name ubuntu1 registry.adinusa.id/btacademy/ubuntu
$ docker run -dit --name ubuntu2 registry.adinusa.id/btacademy/ubuntu
```

![Run Ubuntu1 and Ubuntu2](../../images/2/lab2.4/ubuntu1_ubuntu2.png)

#### 2. Pause Container ubuntu and displays

```powershell
$ docker pause ubuntu1
$ docker pause ubuntu2
```

![Pause Ubuntu Container](../../images/2/lab2.4/ubuntu1_ubuntu2_pause.png)

#### 3. Check resource usage when the ubuntu container is paused and unpause ubuntu1

```powershell
$ docker stats ubuntu1
$ docker stats ubuntu2
```

![Docker Stats Ubuntu1](../../images/2/lab2.4/ubuntu1_stats.png)
![Docker Stats Ubuntu2](../../images/2/lab2.4/ubuntu2_stats.png)
![Unpause Ubuntu1](../../images/2/lab2.4/ubuntu1_unpause.png)

## Practice 7

#### 1. Create database container with limited specifications

![Run MariaDB Container](../../images/2/lab2.4/run_mariadb.png)

```powershell
$ docker container run -d --name ch6_mariadb --memory 256m --cpu-shares 1024 --cap-drop net_raw \
 -e MYSQL_ROOT_PASSWORD=test registry.adinusa.id/btacademy/mariadb:5.5
```

`--memory 256m`: Membatasi alokasi memori maksimum container sebesar 256 mebibyte (256m) melalui cgroup memori kernel Linux. Jika penggunaan RAM melampaui batas dan tidak tersedia ruang swap yang cukup, OOM killer dapat menghentikan proses di dalam container.

`--cpu-shares 1024`: Mengatur bobot alokasi CPU relatif (1024 adalah nilai standar/bawaan di Docker) melalui cgroup CPU. Nilai ini baru berpengaruh saat terjadi perebutan CPU antar-container di host yang sama—bukan batas keras persentase CPU.

`--cap-drop net_raw`: Menghapus Linux capability CAP_NET_RAW dari proses di dalam container. Tanpa net_raw, proses di dalam container tidak dapat membuat raw socket (seperti mengirim paket ICMP ping atau melakukan packet sniffing mentah), sehingga memperketat keamanan jaringan container.

#### 2. Create a wordpress container and connect it to the database container

![Link MariaDB to WordPress](../../images/2/lab2.4/link_mariadb_wordpress.png)

```powershell
$ docker container run -d --name ch6_mariadb --memory 256m --cpu-shares 1024 --cap-drop net_raw \
 -e MYSQL_ROOT_PASSWORD=test registry.adinusa.id/btacademy/mariadb:5.5
```

`--memory 256m`: Membatasi alokasi memori maksimum container sebesar 256 mebibyte (256m) melalui cgroup memori kernel Linux. Jika penggunaan RAM melampaui batas dan tidak tersedia ruang swap yang cukup, OOM killer dapat menghentikan proses di dalam container.

`--cpu-shares 512`: Mengatur bobot alokasi CPU relatif sebesar 512 (setengah dari bobot standar 1024) melalui cgroup CPU, yang berpengaruh saat terjadi perebutan CPU antar-container di host yang sama.

`--cap-drop net_raw`: Menghapus Linux capability CAP_NET_RAW dari proses di dalam container, mencegah pembuatan raw socket (seperti ping/ICMP atau raw packet capture).

#### 3. Check logs, running process, and resource

```powershell
$ docker logs ch6_mariadb
$ docker logs ch6_wordpress
$ docker top ch6_mariadb
$ docker top ch6_wordpress
$ docker stats ch6_mariadb
$ docker stats ch6_wordpress
```

![WordPress Ubuntu1 Ubuntu2](../../images/2/lab2.4/ubuntu1_ubuntu2.png)

#### 4. Test Browsing

Open in browser http://10.10.10.11 then complete the installation

![WordPress Installation 1](../../images/2/lab2.4/wordpress1.png)
![WordPress Installation 2](../../images/2/lab2.4/wordpress2.png)
![WordPress Installation 3](../../images/2/lab2.4/wordpress3.png)
