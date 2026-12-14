# LAB 2.2 : Docker Run Part 1

## Practice 1

<details>
<summary><h3 style="display: inline;">1. Search Image Redis form dockerhub or harbor</h3></summary>

_i choose dockerhub_
<p align="left">
    <img src="../../images/2/lab2.2/search-redis.png" width="60%" alt="Search Redis" />
</p>
</details>

<details>
<summary><h3 style="display: inline;">2. Running Image Redis</h3></summary>
a) Run container foreground
<p align="left">
    <img src="../../images/2/lab2.2/docker-run-foreground.png" width="60%" alt="Run Docker Foreground" />
</p>
b) Run container in background (without and with name)
<p align="left">
    <img src="../../images/2/lab2.2/docker-run-background.png" width="60%" alt="Run Docker Background" />
</p>
</details>

<details>
<summary><h3 style="display: inline;">3. Display Running Container</h3></summary>
<p align="left">
    <img src="../../images/2/lab2.2/display-running-container.png" width="100%" alt="Display Container" />
</p>
</details>

<details>
<summary><h3 style="display: inline;">4. Display All Docker Container</h3></summary>
<p align="left">
    <img src="../../images/2/lab2.2/display-all-container.png" width="100%" alt="Display Container" />
</p>
</details>

<details>
<summary><h3 style="display: inline;">5. Display Container Description</h3></summary>

run `docker inspect CONTAINER_NAME/CONTAINER_ID`

```
student@pod-aqmal101-node01:~$ docker inspect redis1
[
    {
        "Id": "b2179c963bb7f94143f25371a58c6759ad06e5d641d5e5112a77692fb25c1185",
        "Created": "2026-12-12T22:50:35.099444292Z",
        "Path": "docker-entrypoint.sh",
        "Args": [
            "redis-server"
        ],
        "State": {
            "Status": "exited",
            "Running": false,
            "Paused": false,
            "Restarting": false,
            "OOMKilled": false,
            "Dead": false,
            "Pid": 0,
            "ExitCode": 0,
            "Error": "",
            "StartedAt": "2026-12-12T22:50:35.663333059Z",
            "FinishedAt": "2026-12-12T23:37:43.614142688Z"
        },
        "Image": "sha256:eca1379fe8b541831fd5ce4a252c263db0cef4efbfd428a94225dc020aaeb1af",
        "ResolvConfPath": "/var/lib/docker/containers/b2179c963bb7f94143f25371a58c6759ad06e5d641d5e5112a77692fb25c1185/resolv.conf",
        "HostnamePath": "/var/lib/docker/containers/b2179c963bb7f94143f25371a58c6759ad06e5d641d5e5112a77692fb25c1185/hostname",
        "HostsPath": "/var/lib/docker/containers/b2179c963bb7f94143f25371a58c6759ad06e5d641d5e5112a77692fb25c1185/hosts",
        "LogPath": "/var/lib/docker/containers/b2179c963bb7f94143f25371a58c6759ad06e5d641d5e5112a77692fb25c1185/b2179c963bb7f94143f25371a58c6759ad06e5d641d5e5112a77692fb25c1185-json.log",
        "Name": "/redis1",
        "RestartCount": 0,
        "Driver": "overlay2",
        "Platform": "linux",
        "MountLabel": "",
        "ProcessLabel": "",
        "AppArmorProfile": "docker-default",
        "ExecIDs": null,
        "HostConfig": {
            "Binds": null,
            "ContainerIDFile": "",
            "LogConfig": {
                "Type": "json-file",
                "Config": {}
            },
            "NetworkMode": "bridge",
            "PortBindings": {},
            "RestartPolicy": {
                "Name": "no",
                "MaximumRetryCount": 0
            },
            "AutoRemove": false,
            "VolumeDriver": "",
            "VolumesFrom": null,
            "ConsoleSize": [
                18,
                105
            ],
            "CapAdd": null,
            "CapDrop": null,
            "CgroupnsMode": "private",
            "Dns": [],
            "DnsOptions": [],
            "DnsSearch": [],
            "ExtraHosts": null,
            "GroupAdd": null,
            "IpcMode": "private",
            "Cgroup": "",
            "Links": null,
            "OomScoreAdj": 0,
            "PidMode": "",
            "Privileged": false,
            "PublishAllPorts": false,
            "ReadonlyRootfs": false,
            "SecurityOpt": null,
            "UTSMode": "",
            "UsernsMode": "",
            "ShmSize": 67108864,
            "Runtime": "runc",
            "Isolation": "",
            "CpuShares": 0,
            "Memory": 0,
            "NanoCpus": 0,
            "CgroupParent": "",
            "BlkioWeight": 0,
            "BlkioWeightDevice": [],
            "BlkioDeviceReadBps": [],
            "BlkioDeviceWriteBps": [],
            "BlkioDeviceReadIOps": [],
            "BlkioDeviceWriteIOps": [],
            "CpuPeriod": 0,
            "CpuQuota": 0,
            "CpuRealtimePeriod": 0,
            "CpuRealtimeRuntime": 0,
            "CpusetCpus": "",
            "CpusetMems": "",
            "Devices": [],
            "DeviceCgroupRules": null,
            "DeviceRequests": null,
            "MemoryReservation": 0,
            "MemorySwap": 0,
            "MemorySwappiness": null,
            "OomKillDisable": null,
            "PidsLimit": null,
            "Ulimits": null,
            "CpuCount": 0,
            "CpuPercent": 0,
            "IOMaximumIOps": 0,
            "IOMaximumBandwidth": 0,
            "MaskedPaths": [
                "/proc/acpi",
                "/proc/asound",
                "/proc/interrupts",
                "/proc/kcore",
                "/proc/keys",
                "/proc/latency_stats",
                "/proc/sched_debug",
                "/proc/scsi",
                "/proc/timer_list",
                "/proc/timer_stats",
                "/sys/devices/virtual/powercap",
                "/sys/firmware"
            ],
            "ReadonlyPaths": [
                "/proc/bus",
                "/proc/fs",
                "/proc/irq",
                "/proc/sys",
                "/proc/sysrq-trigger"
            ]
        },
        "GraphDriver": {
            "Data": {
                "ID": "b2179c963bb7f94143f25371a58c6759ad06e5d641d5e5112a77692fb25c1185",
                "LowerDir": "/var/lib/docker/overlay2/b7a6984141c0fa2136a7575e416b4b169d0a653239f9990e52fa2ccdb66d5f57-init/diff:/var/lib/docker/overlay2/8fd8ed36ce50f623d34fc394fecc47409e0bed054bdc32c23c2fff74de80878f/diff:/var/lib/docker/overlay2/b0de58303c29c2244d374aefdab5c31bfa1382019e30d2781e8f1a33f2b3d2db/diff:/var/lib/docker/overlay2/ace3697db0c2a8a3e4bb384f2af9da47052bef1dcdb8b4e6531bb8a5822160c9/diff:/var/lib/docker/overlay2/94024ea537d6c9f8dd3dc6bf11d670f387a8324ccf33a8bbd654520ea23672a2/diff:/var/lib/docker/overlay2/eed336b6e329dac00b9e947bf715c421ea793bbd3497d42e9545e5eda02873a7/diff:/var/lib/docker/overlay2/136e19809aef35a725b589bdecd3d170ef6ad8439ebb62c2196cffd331d195ec/diff",
                "MergedDir": "/var/lib/docker/overlay2/b7a6984141c0fa2136a7575e416b4b169d0a653239f9990e52fa2ccdb66d5f57/merged",
                "UpperDir": "/var/lib/docker/overlay2/b7a6984141c0fa2136a7575e416b4b169d0a653239f9990e52fa2ccdb66d5f57/diff",
                "WorkDir": "/var/lib/docker/overlay2/b7a6984141c0fa2136a7575e416b4b169d0a653239f9990e52fa2ccdb66d5f57/work"
            },
            "Name": "overlay2"
        },
        "Mounts": [
            {
                "Type": "volume",
                "Name": "c025899061329b10a4ea8cc36ed53e6a7c64f804bdd198dfbc429aa06bc76d93",
                "Source": "/var/lib/docker/volumes/c025899061329b10a4ea8cc36ed53e6a7c64f804bdd198dfbc429aa06bc76d93/_data",
                "Destination": "/data",
                "Driver": "local",
                "Mode": "",
                "RW": true,
                "Propagation": ""
            }
        ],
        "Config": {
            "Hostname": "b2179c963bb7",
            "Domainname": "",
            "User": "",
            "AttachStdin": false,
            "AttachStdout": false,
            "AttachStderr": false,
            "ExposedPorts": {
                "6379/tcp": {}
            },
            "Tty": false,
            "OpenStdin": false,
            "StdinOnce": false,
            "Env": [
                "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
                "GOSU_VERSION=1.16",
                "REDIS_VERSION=7.0.11",
                "REDIS_DOWNLOAD_URL=http://download.redis.io/releases/redis-7.0.11.tar.gz",
                "REDIS_DOWNLOAD_SHA=ce250d1fba042c613de38a15d40889b78f7cb6d5461a27e35017ba39b07221e3"
            ],
            "Cmd": [
                "redis-server"
            ],
            "Image": "registry.adinusa.id/btacademy/redis",
            "Volumes": {
                "/data": {}
            },
            "WorkingDir": "/data",
            "Entrypoint": [
                "docker-entrypoint.sh"
            ],
            "Labels": {}
        },
        "NetworkSettings": {
            "SandboxID": "",
            "SandboxKey": "",
            "Ports": {},
            "Networks": {
                "bridge": {
                    "IPAMConfig": null,
                    "Links": null,
                    "Aliases": null,
                    "DriverOpts": null,
                    "GwPriority": 0,
                    "NetworkID": "b56df7888b0fcceb4a257e3380635c4482f11e6bf48a80b37e320fd0d4730d3d",
                    "EndpointID": "",
                    "Gateway": "",
                    "IPAddress": "",
                    "MacAddress": "",
                    "IPPrefixLen": 0,
                    "IPv6Gateway": "",
                    "GlobalIPv6Address": "",
                    "GlobalIPv6PrefixLen": 0,
                    "DNSNames": null
                }
            }
        }
    }
]
```

</details>

<details>
<summary><h3 style="display: inline;">6. Display Logs of Docker Container</h3></summary>

run `docker logs CONTAINER_NAME/CONTAINER_ID`

<p align="left">
    <img src="../../images/2/lab2.2/display-docker-logs.png" width="100%" alt="Display Container" />
</p>
</details>

<details>
<summary><h3 style="display: inline;">7. Display Live Stream Resource Used of Docker Container</h3></summary>

run `docker stats CONTAINER_NAME/CONTAINER_ID`

<p align="left">
    <img src="../../images/2/lab2.2/docker-stats.png" width="100%" alt="Display Container" />
</p>
</details>

<details>
<summary><h3 style="display: inline;">8. Display Running Process of Docker Container & Shutdown</h3></summary>

run `docker top CONTAINER_NAME/CONTAINER_ID`

<p align="left">
    <img src="../../images/2/lab2.2/docker-top-stop.png" width="100%" alt="Display Container" />
</p>
</details>


## Practice 2

<details>
<summary><h3 style="display: inline;">1. Search Image and Run</h3></summary>

_i choose dockerhub_

run `docker search IMAGE_NAME`

<p align="left">
    <img src="../../images/2/lab2.2/search_image.png" width="80%" alt="Display Container" />
</p>
</details>

<details>
<summary><h3 style="display: inline;">2. Running Image and Expose Port to Host</h3></summary>

run `docker run -d --name CONTAINER_NAME -p HOST_PORT:CONTAINER_PORT IMAGE_FROM_REGISTRY`

run `docker inspect IMAGE_NAME`


<p align="left">
    <img src="../../images/2/lab2.2/run_inspect_image.png" width="80%" alt="Display Container" />
</p>

`-p 80:80` is to set port 80 to host machine (VM) and set port 80 to container. 

</details>



<details>
<summary><h3 style="display: inline;">2. Running Image and Declare Container Port</h3></summary>

run `docker run -d --name CONTAINER_NAME -p HOST_PORT:CONTAINER_PORT IMAGE_FROM_REGISTRY`


<p align="left">
    <img src="../../images/2/lab2.2/run_inspect_image.png" width="80%" alt="Display Container" />
</p>

`-p 80` is to set port 80 to container and set random port to host. 

</details>

<details>
<summary><h3 style="display: inline;">3. Browsing Test</h3></summary>

run `curl localhost:$(docker port nginx2 80 | cut -d : -f 2)`


<p align="left">
    <img src="../../images/2/lab2.2/browsing_test.png" width="80%" alt="Display Container" />
</p>

`docker port nginx2 80` : Menanyakan kepada Docker pemetaan port host untuk port 80 di dalam container nginx2 (misalnya menghasilkan 0.0.0.0:32768 atau 0.0.0.0:49153).

`| cut -d : -f 2` : Memotong hasil docker port menggunakan karakter titik dua (:) sebagai pemisah (-d :) dan mengambil kolom ke-2 (-f 2), sehingga hanya menyisakan nomor port-nya saja (misalnya 32768). (Catatan: jika output docker port memuat baris IPv6 seperti [::]:32768 di baris kedua, gunakan head -n 1 sebelum cut agar hanya mengambil satu baris nomor port).

`$(...) (command substitution)` : Menjalankan perintah di dalamnya terlebih dahulu lalu menyisipkan hasil nomor port-nya ke posisi tersebut.

`curl localhost:...` : Mengakses layanan web Nginx yang berjalan di nginx2 melalui localhost pada port hasil ekstrak tadi.
</details>


<details>
<summary><h3 style="display: inline;">4. Display Containers and Images</h3></summary>


<p align="left">
    <img src="../../images/2/lab2.2/display_container_images.png" width="100%" alt="Display Container" />
</p>

</details>


