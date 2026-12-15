# Managing the Life Cycle of Containers - Part 1

## Objectives
After completing this section, students should be able to manage the life cycle of a container from creation to deletion.

## Docker Client Verbs
The Docker client, implemented by the `docker` command, provides a set of verbs to create and manage containers. The following figures show a summary of the most commonly used verbs that change container state, and the verbs that query information about running and stopped containers.

Use these two figures as a reference while you learn about the `docker` command verbs along this course.

### Verbs that change container state
![Docker Client Verbs - State](../../images/3/docker-client-verbs-state.png)


The Docker client also provides a set of verbs to obtain information about running and
stopped containers. The following figure shows a Summary of the most commonly used verbs that query information related to Docker containers.

### Verbs that query container information
![Docker Client Verbs - Query](../../images/3/docker-client-verbs-query.png)

Use these two figures as a reference while you learn about the docker command verbs along
this course.

## Creating Containers
The `docker run` command creates a new container from an image and starts a process inside the new container. If the container image is not available locally, this command also tries to download it from the registry.

```powershell
ubuntu@ubuntu20:~$ docker run -d nginx
Unable to find image 'nginx:latest' locally
latest: Pulling from library/nginx
d121f8d1c412: Pull complete
ebd81fc8c071: Pull complete
655316c160af: Pull complete
d15953c0e0f8: Pull complete
2ee525c5c3cc: Pull complete
Digest: sha256:c628b67d21744fce822d22fdcc0389f6bd763daac23a6b77147d0712ea7102d0
Status: Downloaded newer image for nginx:latest
bc17ead1a9a36294d511aa3ce40a667aa851b4337bbd404edb7b78087e81da54
ubuntu@ubuntu20:~$
```

### Running a container in detached mode
Another important option is to run the container as a daemon, running the containerized process in the background. The `-d` option is responsible for running in detached mode.

```powershell
ubuntu@ubuntu20:~$ docker run -d --name my-nginx-container nginx
```

### Naming a container
The management Docker commands require an ID or a name. The `docker ps` command is responsible for displaying these attributes:

| Attribute | Description |
|-----------|-------------|
| **CONTAINER ID** | This ID is generated automatically and must be unique. |
| **NAMES** | This name can be generated automatically or manually specified. |

If desired, the container name can be explicitly defined. The `--name` option is responsible for defining the container name:

```powershell
ubuntu@ubuntu20:~$ docker run -d --name my-nginx-container nginx
```

> **Note**
> The name must be unique. An error is thrown if another container has the same name, including containers that are stopped.

### Overriding the default command
The container image itself specifies the command to run to start the containerized process, but a different one can be specified after the container image name in `docker run`:

```powershell
ubuntu@ubuntu20:~$ docker run nginx ls /usr
bin
games
include
lib
local
sbin
share
src
```

The specified command must exist inside the container image.

> **Note**
> Since a specified command was provided in the previous example, the nginx service does not start.

### Running an interactive shell
Sometimes it is desired to run a container executing a Bash shell. This can be achieved with:

```powershell
ubuntu@ubuntu20:~$ docker run --name my-nginx-container -it nginx /bin/bash
root@190caba3547d:/#
```

Options `-t` and `-i` are usually needed for interactive text-based programs, so they get a proper terminal, but not for background daemons.

## Running Commands in a Container
When a container is created, a default command is executed according to what is specified by the container image. However, it may be necessary to execute other commands to manage the running container.

The `docker exec` command starts an additional process inside a running container:

```powershell
ubuntu@ubuntu20:~$ docker exec 5d0c8fa3c1d9 cat /etc/hostname
5d0c8fa3c1d9
```

The previous example used the container ID to execute the command. It is also possible to use the container name:

```powershell
ubuntu@ubuntu20:~$ docker exec my-nginx-container cat /etc/hostname
5d0c8fa3c1d9
```

## Demonstration: Creating Containers
Follow this step guide as the instructor shows how to create and manipulate containers.

**Step 1.** Run the following command:

```powershell
ubuntu@ubuntu20:~$ docker run --name demo-container nginx dd if=/dev/zero of=/dev/null
```

This command downloads the image from the official Docker registry and starts it using the `dd` command. The container exits when the `dd` command returns the result. For educational purposes, the provided `dd` never stops.

**Step 2.** Open a new terminal window from the node VM and check if the container is running:

```powershell
ubuntu@ubuntu20:~$ docker ps
```

Some information about the container, including the container name `demo-container` specified in the last step, is displayed.

**Step 3.** Open a new terminal window and stop the container using the provided name:

```powershell
ubuntu@ubuntu20:~$ docker stop demo-container
```

**Step 4.** Return to the original terminal window and verify that the container was stopped:

```powershell
ubuntu@ubuntu20:~$ docker ps
```

**Step 5.** Start a new container without specifying a name:

```powershell
ubuntu@ubuntu20:~$ docker run nginx
```

If a container name is not provided, Docker generates a name for the container automatically.

**Step 6.** Open a terminal window and verify the name that was generated:

```powershell
ubuntu@ubuntu20:~$ docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS               NAMES
2ef4addadf8b        nginx               "/docker-entrypoint.…"   3 seconds ago       Up 1 second         80/tcp              busy_newton
```

The `busy_newton` is the generated name. You probably will have a different name for this step.

**Step 7.** Stop the container with the generated name:

```powershell
ubuntu@ubuntu20:~$ docker stop busy_newton
```

**Step 8.** Containers can have a default long-running command. For these cases, it is possible to run a container as a daemon using the `-d` option. For example, when a MySQL container is started it creates the databases and keeps the server actively listening on its port. Another example using `dd` as the long-running command is as follows:

```powershell
ubuntu@ubuntu20:~$ docker run --name demo-container-2 -d nginx dd if=/dev/zero of=/dev/null
```

Stop the container:

```powershell
ubuntu@ubuntu20:~$ docker stop demo-container-2
```

**Step 9.** Another possibility is to run a container to just execute a specific command:

```powershell
ubuntu@ubuntu20:~$ docker run --name demo-container-3 nginx ls /etc
```

This command starts a new container, lists all files available in the `/etc` directory in the container, and exits.

Verify that the container is not running:

```powershell
ubuntu@ubuntu20:~$ docker ps
```

**Step 10.** It is possible to run a container in interactive mode. This mode allows for staying in the container when the container runs:

```powershell
ubuntu@ubuntu20:~$ docker run --name demo-container-4 -it nginx /bin/bash
```

The `-i` option specifies that this container should run in interactive mode, and the `-t` allocates a pseudo-TTY.

Exit the Bash shell from the container:

```powershell
root@7e202f7faf07:/# exit
exit
```

**Step 11.** Remove all stopped containers from the environment:

```powershell
ubuntu@ubuntu20:~$ docker ps -a
ubuntu@ubuntu20:~$ docker rm demo-container demo-container-2 demo-container-3 demo-container-4
```

Remove the container started without a name. Replace `<container_name>` with the container name from Step 5:

```powershell
ubuntu@ubuntu20:~$ docker rm <container_name>
```

**Step 12.** Remove the nginx container image:

```powershell
ubuntu@ubuntu20:~$ docker image ls
ubuntu@ubuntu20:~$ docker image rm nginx
```

This concludes the demonstration.

1. Lihat semua container termasuk yang sudah berhenti:
   ```powershell
   docker ps -a
   ```
2. Hapus container lama yang sama namanya, atau gunakan nama baru:
   ```powershell
   docker rm <nama_container_lama>
   docker run --name <nama_baru> -d nginx
   ```
   Atau tetap gunakan nama lama setelah dihapus:
   ```powershell
   docker run --name <nama> -d nginx
   ```

### Issue: Port Conflict (Host Port Already in Use)

**Gejala:** `docker run -p <port_host>:<port_container>` gagal dengan error `bind: address already in use`.
**Penyebab:** Port di host sudah digunakan oleh proses lain atau container lain.
**Penyelesaian:**
1. Cek proses yang menggunakan port tersebut:
   ```powershell
   sudo lsof -i :<port_host>
   ```
2. Matikan proses tersebut, atau gunakan port host yang berbeda:
   ```powershell
   docker run -d -p <port_host_lain>:<port_container> nginx
   ```

### Issue: Image Not Found / Pull Failed

**Gejala:** `docker run` atau `docker pull` gagal dengan error `Unable to find image` atau `manifest for <image> not found`.
**Penyebab:** Nama image atau tag salah, image tidak ada di registry, atau tidak ada koneksi internet ke registry.
**Penyelesaian:**
1. Pastikan nama image dan tag benar (contoh: `nginx:latest`, bukan `nginx:latestt`).
2. Cek apakah image tersedia di Docker Hub atau registry yang digunakan.
3. Pastikan koneksi internet ke registry stabil, lalu coba pull ulang:
   ```powershell
   docker pull <nama_image>:<tag>
   ```

### Issue: Container Exits Immediately After Start

**Gejala:** Container dibuat dengan `docker run -d` tetapi statusnya langsung `Exited` saat dicek dengan `docker ps`.
**Penyebab:** Proses utama di dalam container selesai berjalan (tidak ada proses foreground yang tetap running), atau entrypoint gagal.
**Penyelesaian:**
1. Lihat log container untuk mengetahui penyebab keluar:
   ```powershell
   docker logs <nama_container>
   ```
2. Jika ingin container tetap running untuk keperluan uji coba, jalankan perintah yang tidak langsung selesai:
   ```powershell
   docker run -d --name <nama> nginx
   ```
   atau gunakan `tail -f /dev/null` sebagai command pengganti.
3. Jika ingin tetap melihat isi container yang sudah exit, gunakan:
   ```powershell
   docker start -ai <nama_container>
   ```
