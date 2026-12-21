# Health Check
The HEALTHCHECK instruction has two forms:

- `HEALTHCHECK [OPTIONS] CMD command` (check container health by running a command inside the container)

- `HEALTHCHECK NONE` (disable any healthcheck inherited from the base image)

The HEALTHCHECK instruction tells Docker how to test a container to check that it is still working. This can detect cases such as a web server that is stuck in an infinite loop and unable to handle new connections, even though the server process is still running.

When a container has a healthcheck specified, it has a health status in addition to its normal status. This status is initially starting. Whenever a health check passes, it becomes healthy (whatever state it was previously in). After a certain number of consecutive failures, it becomes unhealthy.

The options that can appear before CMD are:

- `--interval=DURATION` (default: 30s)
- `--timeout=DURATION` (default: 30s)
- `--start-period=DURATION` (default: 0s)
- `--retries=N` (default: 3)

The health check will first run interval seconds after the container is started, and then again interval seconds after each previous check completes.

If a single run of the check takes longer than timeout seconds then the check is considered to have failed.

It takes retries consecutive failures of the health check for the container to be considered unhealthy.

start period provides initialization time for containers that need time to bootstrap. Probe failure during that period will not be counted towards the maximum number of retries. However, if a health check succeeds during the start period, the container is considered started and all consecutive failures will be counted towards the maximum number of retries.

There can only be one HEALTHCHECK instruction in a Dockerfile. If you list more than one then only the last HEALTHCHECK will take effect.

The command after the CMD keyword can be either a shell command (e.g. HEALTHCHECK CMD /bin/check-running) or an exec array (as with other Dockerfile commands; see e.g. ENTRYPOINT for details).

The command’s exit status indicates the health status of the container. The possible values are:

- 0: success - the container is healthy and ready for use
- 1: unhealthy - the container is not working correctly
- 2: reserved - do not use this exit code

For example, to check every five minutes or so that a web-server is able to serve the site’s main page within three seconds:

```powershell
HEALTHCHECK --interval=5m --timeout=3s \
  CMD curl -f http://localhost/ || exit 1
```

To help debug failing probes, any output text (UTF-8 encoded) that the command writes on stdout or stderr will be stored in the health status and can be queried with docker inspect. Such output should be kept short (only the first 4096 bytes are stored currently).

When the health status of a container changes, a `health_status` event is generated with the new status.

## Health Check Command
#### Health Check Command Defining the Image (Dockerfile)
```powershell
FROM nginx:1.13-alpine

HEALTHCHECK --interval=5s --retries=2 \
    CMD nc -vz -w 2 localhost 80 || exit 1
```

#### Health Check Command while Run Container
```powershell
docker container run --name=healthcheck_ex -d \
    --health_cmd='nc -vz -w 2 localhost 80 || exit 1'
    nginx:1.13-alpine
```

- `CMD`: Menandakan perintah yang dieksekusi oleh Docker daemon di dalam container setiap interval HEALTHCHECK (pada contoh Anda: --interval=5s, dicoba ulang maksimal --retries=2).

- `nc (netcat)`: Utilitas jaringan untuk membuka koneksi TCP/UDP.

- `-v (verbose)`: Menampilkan detail proses koneksi (berguna saat debugging).

- `-z (zero-I/O mode)`: Hanya memindai/menguji apakah port terbuka tanpa mengirim data payload.

- `-w 2`: Batas timeout koneksi 2 detik agar health check tidak menggantung terlalu lama.

- `localhost 80`: Target pengujian—port 80 di dalam container itu sendiri (tempat Nginx mendengarkan).

- `|| exit 1`: Operator logika OR. Jika nc gagal (keluar dengan kode non-zero, misalnya port 80 tertutup atau timeout), bagian kanan dijalankan dan mengakhiri probe dengan exit code 1 (unhealthy). Jika nc berhasil (0), || dilewati dan statusnya healthy.