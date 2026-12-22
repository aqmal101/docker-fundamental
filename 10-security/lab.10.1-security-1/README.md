# Lab 10.1 Security
- _This is self lab that not include from Adinusa Learn Module_ 

- _This is self lab provided by Gemini NotebookLM_ 

> Execute in Node01

### Security practice 01 (Non-Root, Capabilities & No New Privileges)

#### 1. Create working directory.
```powershell
cd $HOME
mkdir sec-latihan01
cd sec-latihan01
```
![image](../../images/10/lab10.1/create_dir.png)


#### 2. Run baseline container (default root & default capabilities) and check identity.
```powershell
docker run --rm --name sec-default registry.adinusa.id/btacademy/alpine sh -c 'id; ping -c 1 127.0.0.1 || true'
```

![image](../../images/10/lab10.1/docker_run_baseline.png)


- `--rm`: Otomatis menghapus container setelah proses utamanya selesai (Exited), sehingga tidak menumpuk di docker ps -a (berbeda dengan perintah tanpa --rm yang tersisa di daftar container mati).

- `sh -c '...'`: Menjalankan shell POSIX (sh) di dalam container untuk mengeksekusi string perintah di dalam tanda kutip tunggal sebagai satu skrip singkat.

- `id`: Menampilkan identitas user dan group aktif di dalam container (pada baseline bawaan, biasanya uid=0(root) gid=0(root)).

- `;`: Pemisah perintah sekuensial di shell—ping tetap dijalankan setelah id selesai, terlepas dari hasil id.

- `ping -c 1 127.0.0.1`: Mengirim tepat 1 paket ICMP echo request ke alamat loopback 127.0.0.1 agar tidak loop tak terbatas.

- `|| true`: Operator logika OR; jika ping keluar dengan kode error (misalnya karena capability CAP_NET_RAW dicabut dengan --cap-drop net_raw / ALL atau utilitas ping tidak diizinkan), true mengembalikan exit code 0 sehingga seluruh perintah tidak memicu kegagalan di skrip/otomatisasi.

#### 3. Run hardened container (non-root user, drop all capabilities, block privilege escalation).
```powershell
docker run --rm --name sec-hardened \
  --user 1000:1000 \
  --cap-drop=ALL \
  --security-opt=no-new-privileges:true \
  registry.adinusa.id/btacademy/alpine sh -c 'id; ping -c 1 127.0.0.1 || echo "OK: ICMP/NET_RAW blocked"'
```
![image](../../images/10/lab10.1/docker_run_hardened.png)



#### 4. Check security options on Docker daemon and container config.
```powershell
docker info --format '{{.SecurityOptions}}'
```
![image](../../images/10/lab10.1/docker_info.png)


#### 5. Clean up (if any leftover container exists).
```powershell
docker rm -f sec-default sec-hardened 2>/dev/null || true
```
![image](../../images/10/lab10.1/rm_containers.png)

## Practice Explanation
Pada Security practice 01 (yang menguji non-root user, drop capabilities, dan no-new-privileges), inti praktik ini adalah membandingkan container bawaan Docker (longgar) dengan container yang sudah diketatkan (hardened) agar memahami prinsip least privilege.

Berikut alur lengkap yang terjadi dari langkah 1 sampai 5:

#### 1. Persiapan direktori kerja (sec-latihan01):

Membuat folder khusus agar latihan keamanan terpisah rapi dari lab sebelumnya.

#### 2. Menjalankan baseline container (sec-default):

- Docker menjalankan image Alpine dengan setelan bawaan: proses berjalan sebagai `root (uid=0(root) gid=0(root))` dan membawa Linux capabilities default (termasuk `CAP_NET_RAW`).

- Saat `ping -c 1 127.0.0.1` dijalankan, paket ICMP biasanya berhasil (atau tidak diblokir oleh capabilities).

- Karena ada `--rm`, container otomatis dihapus begitu perintah `id; ping ...` selesai.

#### 3. Menjalankan hardened container (sec-hardened):

- `--user 1000:1000`: Memaksa proses berjalan sebagai pengguna biasa (non-root) dengan UID/GID 1000, bukan root. Jika ada celah di aplikasi, penyerang tidak langsung mendapat hak root di dalam container.

- `--cap-drop=ALL`: Mencabut seluruh Linux capabilities bawaan dari container. Akibatnya, operasi jaringan tingkat rendah seperti raw socket untuk ping langsung ditolak oleh kernel (muncul pesan "OK: ICMP/NET_RAW diblokir").

- `--security-opt=no-new-privileges:true`: Memblokir proses di dalam container agar tidak bisa menaikkan hak aksesnya lagi (misalnya lewat binary ber-bit setuid/setgid seperti sudo atau su).

#### 4. Mengecek fitur keamanan aktif di daemon Docker (docker info):

- Menampilkan daftar mekanisme keamanan bawaan kernel/daemon yang aktif di node Anda (seperti apparmor, seccomp, cgroupns, dll.).

#### 5. Pembersihan akhir (docker rm -f ...):

- Bertindak sebagai jaring pengaman untuk memastikan tidak ada sisa container latihan yang tertinggal bila ada perintah yang sempat gagal atau diulang tanpa --rm.

> Kesimpulan utamanya: Pada practice 01, Anda melihat langsung bagaimana tiga flag sederhana (--user, --cap-drop=ALL, dan --security-opt=no-new-privileges:true) langsung memangkas hak akses container dari root dengan capabilities standar menjadi proses biasa yang jauh lebih terbatas.
