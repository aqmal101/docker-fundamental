# Lab9.1 - Health Check

> Execute in Node01

## Health Check practice 01

#### 1. Create working directory
```powershell
cd $HOME
mkdir hc-latihan01
cd hc-latihan01
```
![image](../../images/9/lab9.1/create_dir.png)

#### 2. Create Dockerfile.
```powershell
vim Dockerfile
```
```powershell
FROM registry.adinusa.id/btacademy/docker-http-server:health
HEALTHCHECK --interval=1s --retries=3 \
	CMD curl --fail http://localhost:80/ || exit 1
```
![image](../../images/9/lab9.1/dockerfile.png)

- `HEALTHCHECK --interval=1s --retries=3`: Menjadwalkan pengecekan kesehatan setiap 1 detik, dan menandai container sebagai unhealthy setelah 3 kali percobaan gagal berturut-turut.

- `CMD curl --fail http://localhost:80/ || exit 1`: Menjalankan curl ke port 80 di dalam container; jika gagal (--fail atau timeout/koneksi ditolak), operator || memicu exit 1 agar Docker mencatat status gagal.

#### 3. Create image from dockerfile.
```powershell
docker build -t http-healthcheck .
```
![image](../../images/9/lab9.1/docker_build.png)

#### 4. Run image.
```powershell
docker run -d -p 81:80 --name http-healthcheck http-healthcheck
```
![image](../../images/9/lab9.1/docker_run.png)

#### 5. Check image.
```powershell
docker ps # check the status section
```
![image](../../images/9/lab9.1/docker_ps.png)

#### 6. Check with curl.

```powershell
curl http://localhost:81/ # then accessible
```
![image](../../images/9/lab9.1/curl_test.png)

#### 7. Check for unhealthy.
```powershell
curl http://localhost:81/unhealthy
```
![image](../../images/9/lab9.1/curl_unhealthy.png)

#### 8. Check the docker container status.
```powershell
docker container ls
```
![image](../../images/9/lab9.1/container_ls.png)

#### 9. Check with curl.
```powershell
curl http://localhost:81/
```
![image](../../images/9/lab9.1/curl_test.png)

---
## Health Check practice 02

#### 1. Create a new directory.
```powershell
cd $HOME
mkdir hc-latihan02
cd hc-latihan02
```
![image](../../images/9/lab9.1/create_dir2.png)

#### 2. Create server.js file.
```powershell
vim server.js
```

```powershell
"use strict";
const http = require('http');

function createServer () {
	return http.createServer(function (req, res) {
		res.writeHead(200, {'Content-Type': 'text/plain'});
		res.end('OK\n');
	}).listen(8080);
}

let server = createServer();

http.createServer(function (req, res) {
	res.writeHead(200, {'Content-Type': 'text/plain'});
	if (server) {
		server.close();
		server = null;
		res.end('Shutting dow\n');
	} else {
		server = createServer();
		res.end('Starting u\n');
	}
}).listen(8081);
```
![image](../../images/9/lab9.1/server.js.png)

#### 3. Create Dockerfile.
```powershell
vim Dockerfile
```

```powershell
FROM registry.adinusa.id/btacademy/node
COPY server.js /
EXPOSE 8080 8081
HEALTHCHECK --interval=5s --timeout=10s --retries=3 CMD curl -sS 127.0.0.1:8080 || exit 1
CMD ["node","server.js"]
```
![image](../../images/9/lab9.1/dockerfile2.png)


- `FROM registry.adinusa.id/btacademy/node`: Mengambil base image Node.js dari registry lab.

- `COPY server.js /`: Menyalin berkas `server.js` dari konteks build ke direktori root (/server.js) di dalam container.

- `EXPOSE 8080 8081`: Mendokumentasikan bahwa proses di dalam container memakai port 8080 dan 8081.

- `HEALTHCHECK --interval=5s --timeout=10s --retries=3 CMD curl -sS 127.0.0.1:8080 || exit 1`: Memeriksa [http://127.0.0.1:8080](http://127.0.0.1:8080) tiap 5 detik (batas waktu 10 detik per cek); jika gagal 3 kali berturut-turut, status container menjadi unhealthy.

- `CMD ["node","server.js"]`: Menjalankan server Node.js sebagai proses utama container.

#### 4. Create image from dockerfile.
```powershell
docker build -t node-server .
```
![image](../../images/9/lab9.1/docker_build2.png)


#### 5. Run image.
```powershell
docker run -d --name nodeserver -p 18080:8080 -p 8081:8081 node-server
```
![image](../../images/9/lab9.1/docker_run2.png)


#### 6. Check container (res = OK).
```powershell
curl 127.0.0.1:18080
docker ps 
docker inspect --format "{{ json .State.Health }}" nodeserver | jq .
```
![image](../../images/9/lab9.1/container_check_ok.png)


#### 7. Check container (res = Shutting Down).
```powershell
curl 127.0.0.1:8081
docker ps 
docker inspect --format "{{ json .State.Health }}" nodeserver | jq .
```
![image](../../images/9/lab9.1/container_check_shutting_down.png)


#### 8. Check Container (res = Starting Up).
```powershell
curl 127.0.0.1:8081
docker ps
docker inspect --format "{{ json .State.Health }}" nodeserver | jq .
```
![image](../../images/9/lab9.1/container_check_starting_up.png)
