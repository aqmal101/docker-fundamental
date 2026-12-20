# Lab 8.1: Configuring Logging Driver

> Execute in Node01

#### 1. Create daemon.json file.

```powershell
sudo vim /etc/docker/daemon.json
```
```powershell
...
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "100"
  }
}
...
```

#### 2. Restart Daemon dan Docker.
```powershell
sudo systemctl daemon-reload
sudo systemctl restart docker
```

#### 3. Run container.
```powershell
docker run --name alpine --log-driver json-file --log-opt max-size=10m registry.adinusa.id/btacademy/alpine echo hello world   
```
![docker run alpine](../../images/8/lab8.1/docker_run_alpine.png)

- `--log-driver json-file`: Memaksa Docker memakai logging driver json-file untuk container ini (menulis stdout/stderr ke berkas <ID>-json.log, mengesampingkan driver bawaan daemon jika berbeda).

- `--log-opt max-size=10m`: Membatasi ukuran tiap berkas log maksimal 10 mebibyte (10m) sebelum Docker melakukan rotasi log.

- `echo hello world`: Perintah utama yang dijalankan di dalam container. Setelah mencetak hello world, container langsung berhenti (Exited (0)).

#### 4. Check the logs in the docker directory.
```powershell
sudo cat /var/lib/docker/containers/$(docker ps --no-trunc -a | grep 'alpine' | awk '{print $1}')/$(docker ps --no-trunc -a | grep 'alpine' | awk '{print $1}')-json.log | jq .
```
![docker run alpine](../../images/8/lab8.1/view_json_log.png)

-`$(docker ps --no-trunc -a | grep 'alpine' | awk '{print $1}')`
  - `docker ps --no-trunc -a`: Menampilkan semua container (termasuk yang Exited) dengan ID lengkap (tidak terpotong).

  - `grep 'alpine'`: Menyaring baris yang memuat kata alpine.

  - `awk '{print $1}'`: Mengambil kolom pertama (ID container).

OR

```powershell
$ docker ps --no-trunc -a | grep 'alpine' | awk '{print $1}'

$ sudo cat /var/lib/docker/containers/CONTAINER/[DOCKER_ID]-json.log
```
![cek logs](../../images/8/lab8.1/docker_ps_cat_log.png)
