# Managing Docker Container

Bab 3 membahas manajemen container Docker: siklus hidup container, volume, jaringan, dan registry (publik maupun private). Setiap sub bab berisi langkah praktik, referensi perintah, dan bagian troubleshooting untuk masalah yang sering ditemui selama praktik.

## Daftar Isi

| No | Sub Bab | Deskripsi | Masalah yang Dicatak | Link |
|----|---------|-----------|----------------------|------|
| 1 | [3.1 Managing the Life Cycle of Containers - Part 1](./3.1-managing-containers-life-cycle-1/README.md) | Membuat container, menjalankan perintah di dalam container, dan manajemen dasar siklus hidup container. | Container name conflict, port conflict, image not found / pull failed, container exits immediately | [Troubleshooting](./3.1-managing-containers-life-cycle-1/README.md#troubleshooting) |
| 2 | [3.2 Managing the Life Cycle of Containers - Part 2](./3.2-managing-containers-life-cycle-2/README.md) | List, inspect, stop, kill, restart, dan remove container. | Container name conflict, port conflict, container cannot be stopped / frozen, cannot remove running container | [Troubleshooting](./3.2-managing-containers-life-cycle-2/README.md#troubleshooting) |
| 3 | [3.3 Public & Private Registry](./3.3-public-and-private-registry/README.md) | Docker registry, rate limit Docker Hub, Harbor private registry, dan autentikasi registry. | Docker Hub pull rate limit, authentication error, connection refused, push denied / repository not found, image tag mismatch | [Troubleshooting](./3.3-public-and-private-registry/README.md#troubleshooting) |
| 4 | [3.4 Docker Volumes](./3.4-docker-volumes/README.md) | Docker volume, volume driver (NFS, SSHFS, CIFS), backup/restore, dan remove volume. | Volume permission denied, volume not found, NFS connection refused, volume data lost, cannot remove volume, volume driver plugin not found | [Troubleshooting](./3.4-docker-volumes/README.md#troubleshooting) |
| 5 | [3.5 Docker Networks](./3.5-docker-networks/README.md) | Network driver (bridge, host, overlay, macvlan, none), dan penggunaan jaringan container. | Port conflict, komunikasi antar jaringan, container not reachable by name, port mapping with host network mode | [Troubleshooting](./3.5-docker-networks/README.md#troubleshooting) |
| 6 | [Lab 3.1: Mount Volume](./lab3.1-mount-volume/README.md) | Praktik mount volume pada container. | Volume not mounted, container not running after mount | [Troubleshooting](./lab3.1-mount-volume/README.md#troubleshooting) |
| 7 | [Lab 3.2: Mount Volume with NFS Server](./lab3.2-mount-volume-with-nfs-server/README.md) | Praktik mount volume menggunakan NFS server dengan Docker. | NFS port 2049 conflict, NFS mount permission denied | [Troubleshooting](./lab3.2-mount-volume-with-nfs-server/README.md#troubleshooting) |

## Index Troubleshooting per Jenis Masalah

Berikut adalah daftar ringkas masalah yang sering ditemui selama praktik bab 3, dengan arahan ke sub bab tempat penanganannya dibahas secara detail.

| Jenis Masalah | Sub Bab Tempat Dicatak | Link |
|---------------|------------------------|------|
| Port conflict (host port already in use) | 3.1 Life Cycle Part 1, 3.2 Life Cycle Part 2, 3.5 Docker Networks | [3.1](./3.1-managing-containers-life-cycle-1/README.md#troubleshooting) · [3.2](./3.2-managing-containers-life-cycle-2/README.md#troubleshooting) · [3.5](./3.5-docker-networks/README.md#troubleshooting) |
| Container name conflict | 3.1 Life Cycle Part 1, 3.2 Life Cycle Part 2 | [3.1](./3.1-managing-containers-life-cycle-1/README.md#troubleshooting) · [3.2](./3.2-managing-containers-life-cycle-2/README.md#troubleshooting) |
| Volume permission denied / volume not mounted | 3.4 Docker Volumes, Lab 3.1 | [3.4](./3.4-docker-volumes/README.md#troubleshooting) · [Lab 3.1](./lab3.1-mount-volume/README.md#troubleshooting) |
| Volume not found / no such volume | 3.4 Docker Volumes | [3.4](./3.4-docker-volumes/README.md#troubleshooting) |
| Volume data lost after container removed | 3.4 Docker Volumes | [3.4](./3.4-docker-volumes/README.md#troubleshooting) |
| Cannot remove volume (volume in use) | 3.4 Docker Volumes | [3.4](./3.4-docker-volumes/README.md#troubleshooting) |
| Volume driver plugin not found | 3.4 Docker Volumes | [3.4](./3.4-docker-volumes/README.md#troubleshooting) |
| NFS port 2049 conflict / mount refused | 3.4 Docker Volumes, Lab 3.2 | [3.4](./3.4-docker-volumes/README.md#troubleshooting) · [Lab 3.2](./lab3.2-mount-volume-with-nfs-server/README.md#troubleshooting) |
| Container not running after volume mount | Lab 3.1 | [Lab 3.1](./lab3.1-mount-volume/README.md#troubleshooting) |
| Docker Hub pull rate limit | 3.3 Public & Private Registry | [3.3](./3.3-public-and-private-registry/README.md#troubleshooting) |
| Image not found / pull failed | 3.1 Life Cycle Part 1 | [3.1](./3.1-managing-containers-life-cycle-1/README.md#troubleshooting) |
| Image tag mismatch / wrong tag | 3.3 Public & Private Registry | [3.3](./3.3-public-and-private-registry/README.md#troubleshooting) |
| Push denied / repository not found | 3.3 Public & Private Registry | [3.3](./3.3-public-and-private-registry/README.md#troubleshooting) |
| Private registry authentication error | 3.3 Public & Private Registry | [3.3](./3.3-public-and-private-registry/README.md#troubleshooting) |
| Private registry connection refused | 3.3 Public & Private Registry | [3.3](./3.3-public-and-private-registry/README.md#troubleshooting) |
| Container exits immediately after start | 3.1 Life Cycle Part 1 | [3.1](./3.1-managing-containers-life-cycle-1/README.md#troubleshooting) |
| Container cannot be stopped / frozen | 3.2 Life Cycle Part 2 | [3.2](./3.2-managing-containers-life-cycle-2/README.md#troubleshooting) |
| Cannot remove running container | 3.2 Life Cycle Part 2 | [3.2](./3.2-managing-containers-life-cycle-2/README.md#troubleshooting) |
| Container cannot communicate across different networks | 3.5 Docker Networks | [3.5](./3.5-docker-networks/README.md#troubleshooting) |
| Container cannot be reached by container name | 3.5 Docker Networks | [3.5](./3.5-docker-networks/README.md#troubleshooting) |
| Port mapping not working with host network mode | 3.5 Docker Networks | [3.5](./3.5-docker-networks/README.md#troubleshooting) |

## Cara Membaca

- Setiap sub bab ditulis secara mandiri, sehingga kamu dapat membaca sesuai urutan praktik yang kamu ikuti.
- Jika menemui error saat praktik, cek bagian **Troubleshooting** di sub bab terkait terlebih dahulu.
- Untuk masalah yang muncul di beberapa sub bab (misal port conflict), silakan merujuk ke index di atas untuk melihat semua lokasi penanganannya.

---

**Catatan:** Repository ini adalah jurnal pembelajaran pribadi. Dokumentasi dan pengalaman praktik mencerminkan aktivitas belajar aktual.