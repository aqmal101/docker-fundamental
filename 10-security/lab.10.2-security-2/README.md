# Lab 10.1 Security
- _This is self lab that not include from Adinusa Learn Module_ 

- _This is self lab provided by Gemini NotebookLM_ 

> Execute in Node01

### Security practice 02 (Read-Only Filesystem, Loopback Port Bind & Secret Mount)

#### 1. Create a new directory.
```powershell
cd $HOME
mkdir sec-latihan02
cd sec-latihan02
```
![image](../../images/10/lab10.2/create_dir.png)

#### 2. Create a dummy secret file with strict permissions.
```powershell
echo "SECRET_KEY_XXX" > db_pass.txt
chmod 600 db_pass.txt
```
![image](../../images/10/lab10.2/create_file.png)


#### 3. Run Nginx container with read-only root filesystem, tmpfs, minimal capabilities, loopback-only port bind (`127.0.0.1:8082`), and read-only secret mount.
```powershell
docker run -d \
  --name sec-nginx \
  --read-only \
  --tmpfs /run:rw,noexec,nosuid,size=16m,mode=0755 \
  --tmpfs /var/cache/nginx:rw,noexec,nosuid,size=32m,mode=0755 \
  --cap-drop ALL \
  --cap-add CHOWN \
  --cap-add SETGID \
  --cap-add SETUID \
  --cap-add NET_BIND_SERVICE \
  --security-opt no-new-privileges:true \
  --mount type=bind,source="$(pwd)/db_pass.txt",target=/run/secrets/db_pass,readonly \
  -p 127.0.0.1:8082:80 \
  registry.adinusa.id/btacademy/nginx:latest
```
![image](../../images/10/lab10.2/docker_run.png)

- `--read-only` : Mengaktifkan mode read-only pada root filesystem container.
- `--tmpfs /run:rw,noexec,nosuid,size=16m,mode=0755` : Membuat filesystem sementara (*temporary filesystem*) berbasis RAM pada directory `/run`
   - `/run` :	Direktori yang akan dipasangi tmpfs.
   - `rw` :	Mengizinkan proses membaca dan menulis.
   - `noexec`	: Mencegah eksekusi file secara langsung dari filesystem ini.
   - `nosuid` :	Mengabaikan efek permission SUID dan SGID.
   - `size=16m` :	Membatasi ukuran tmpfs hingga 16 MB.
   - `mode=0755`:	Mengatur permission direktori menjadi rwxr-xr-x. 
- `--tmpfs /var/cache/nginx:rw,noexec,nosuid,size=32m,mode=0755`: Membuat filesystem sementara (*temporary filesystem*) untuk menyimpan cache dan file sementara Nginx.
- `--cap-drop ALL` : Menghapus seluruh capabilities bawaan, menerapkan konsep **Least Privillege** (memberi proses hak akses yang benar2 dibutuhkan).
- `--cap-down CHOWN`: Memberi izin kepada proses untuk mengubah kepemilikan direktori atau file
- `--cap-add SETGID`: Memberikan izin kepada proses untuk mengubah Group ID (GID).
- `--cap-add SETUID`: Memberikan izin kepada proses untuk mengubah User ID (UID).
- `--cap-add NET_BIND_SERVICE`: Memberikan izin kepada proses untuk menggunakan port jaringan yang termasuk kategori privileged port.
- `--security-opt no-new-privileges:true`: mencegah proses memperoleh hak istimewa tambahan melalui mekanisme seperti:
  - Eksekusi file SUID.
  - Eksekusi file SGID.
  - Mekanisme privilege escalation tertentu melalui execve().
- `--mount type=bind,source="$(pwd)/db_pass.txt",target=/run/secrets/db_pass,readonly`: Memberikan file secret dari host ke dalam container.
  - `type=bind`:	Menggunakan bind mount.
  - `source="$(pwd)/db_pass.txt"`:	Lokasi file sumber di host.
  - `target=/run/secrets/db_pass`:	Lokasi file di dalam container.
  - `readonly`:	Membuat mount hanya dapat dibaca oleh container.
- `-p 127.0.0.1:8082:80`: Digunakan untuk memetakan port host ke port container.
> IP_HOST:HOST_PORT:CONTAINER_PORT


#### 4. Check container status and port binding.
```powershell
docker ps --filter "name=^/sec-nginx$"
```
![image](../../images/10/lab10.2/ps_filter.png)


#### 5. Check web service with curl from localhost.
```powershell
curl -I http://127.0.0.1:8082
```
![image](../../images/10/lab10.2/curl.png)


#### 6. Verify root filesystem and secret file are read-only.
-  Verify root filesystem is read-only
```bash
docker exec sec-nginx sh -c '
if touch /test_write 2>/dev/null; then
    echo "FAILED: root filesystem is writable"
    rm -f /test_write
    exit 1
else
    echo "OK: root filesystem is read-only"
fi'
```
![image](../../images/10/lab10.2/filesystem_ro.png)


- Verify secret file is readable on Nginx prosess (`UID 101`)
```bash
docker exec --user 101 sec-nginx sh -c '
if [ -r /run/secrets/db_pass ]; then
    echo "OK: secret file is readable"
    cat /run/secrets/db_pass
else
    echo "FAILED: secret file is not readable"
    exit 1
fi'
```
![image](../../images/10/lab10.2/secret_readable_101.png)

- Verify secret file is read-only on Nginx process (`UID 101`)
```bash
docker exec --user 101 sec-nginx sh -c '
if echo "hack" >> /run/secrets/db_pass 2>/dev/null; then
    echo "FAILED: secret file is writable"
    exit 1
else
    echo "OK: secret file is read-only"
fi'
```
![image](../../images/10/lab10.2/secret_cant_write_nginx.png)


- Verify secret contain remains unchanged
```bash
docker exec --user 101 sec-nginx cat /run/secrets/db_pass
```
![image](../../images/10/lab10.2/content_unchanged.png)



#### 7. Inspect container security configuration.
```powershell
docker inspect --format 'ReadonlyRootfs={{.HostConfig.ReadonlyRootfs}} | CapDrop={{.HostConfig.CapDrop}} | CapAdd={{.HostConfig.CapAdd}} | SecurityOpt={{.HostConfig.SecurityOpt}}' sec-ngin
```
![image](../../images/10/lab10.2/docker_inspect.png)


#### 8. Clean up container and test file after finished.
```powershell
docker rm -f sec-nginx
rm -f db_pass.tx
```
![image](../../images/10/lab10.2/rm_container_file.png)

# Configuration Overview
Ringkasan keseluruhan konfigurasi
Secara keseluruhan, konfigurasi ini menerapkan beberapa lapisan keamanan:

| Aspek keamanan |	Konfigurasi |	Tujuan |
| --- | --- | --- |
| Filesystem | `--read-only`|	Mencegah perubahan root filesystem.|
| Temporary storage|	`--tmpfs`	|Menyediakan lokasi sementara yang dapat ditulis.|
| Linux capabilities|	`--cap-drop ALL`	| Menghapus hak istimewa bawaan.|
| Least privilege|	`--cap-add`	| Memberikan izin yang diperlukan saja.|
| Privilege escalation |	`no-new-privileges:true` | Mencegah proses memperoleh privilege baru |
| Secret management|	Bind `mount readonly` |	Memberikan akses baca terhadap secret |
| Network exposure | `127.0.0.1:8082:80` |	Membatasi akses layanan ke host lokal |