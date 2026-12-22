# Logging and Error Handling
Docker handles logging and error management around a single core principle: containers should treat logs as continuous event streams (stdout and stderr) rather than writing to static files inside the container filesystem.

Here is how logging and error handling work together in Docker, along with practical configurations to keep a server reliable.

### 1. How Docker Logging Works

By default, the Docker daemon captures everything your main container process (PID 1) sends to standard output (`stdout`) and standard error (`stderr`).
- Default Driver (`json-file`). Docker formats these streams as JSON objects containing the message, stream type (`stdout`/`stderr`), and timestamp, saving them on the host at `/var/lib/docker/containers/<container-id>/<container-id>-json.log`.

- Viewing Logs. Use `docker logs <container>` to inspect output. Helpful flags include -f (follow live), `--tail 100` (last 100 lines), `-t` (timestamps), and `--since 10m`.

- Legacy Apps Writing to Files. If an application (like a custom Nginx or Java setup) insists on writing to `/var/log/app.log` instead of the console, docker logs will appear empty. The standard workaround in a `Dockerfile` is symlinking those log files to the standard streams:

```powershell
# dockerfile
RUN ln -sf /dev/stdout /var/log/nginx/access.log \
    && ln -sf /dev/stderr /var/log/nginx/error.log
```
> Use this script carefully

### 2. Preventing Disk Exhaustion (Log Rotation)

Left at default settings, Docker never deletes json-file logs. A chatty app or an error loop can quickly consume all available disk space on a VPS.
```powershell
{
  "log-driver": "local",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```
> Use this script carefully

Using the local driver (or `json-file` with `"compress"`: `"true"`) keeps disk usage tightly bounded—in this case, a maximum of 30 MB per container. 

### 3. Error Handling Strategies in Docker

Effective error handling happens across three layers: inside the container startup, at the container runtime level, and via health monitoring.

#### A. Entrypoint & Startup Scripts

If you use a shell script (`entrypoint.sh`) to initialize your app before starting it, silent failures are common unless you enforce strict error rules: 

```bash
#!/bin/sh
set -euo pipefail  # Exit immediately on any command error or unset variable

# Validate required configuration early
: "${DATABASE_URL:?Error: DATABASE_URL is not set}"

# Use 'exec' so the app becomes PID 1 and receives OS signals (SIGTERM) directly
exec "$@"
```

> Use this script carefully


• Why `exec "$@"` matters. Without `exec`, the shell stays as PID 1 and often swallows SIGTERM signals during `docker stop`, causing Docker to wait 10 seconds and forcefully kill (SIGKILL) the app instead of letting it shut down gracefully.

#### B. Exit Codes & Restart Policies
Docker relies on Linux exit codes to know if a container failed:
• `Exit 0`. Clean, intentional shutdown.
• `Exit 1` (or any non-zero). Application crash or runtime error.
• `Exit 137`. Killed forcefully (`SIGKILL`), almost always caused by the host running out of memory (OOMKilled). You can verify this with `docker inspect <container> --format='{{.State.OOMKilled}}'`.

To recover automatically from crashes, set a restart policy in `docker-compose.yml` or `docker run`:

```powershell
# yaml
services:
  api:
    image: my-api:latest
    restart: unless-stopped  # Restarts on crashes and server reboots, unless manually stopped
```
> Use this script carefully

> Note:\
Avoid restart: always during debugging if a broken container is looping rapidly and flooding logs. 

#### C. Healthchecks (Catching Silent Hangs)

A process can remain running (preventing a non-zero exit code) while deadlocked or unable to reach its database. Define a `HEALTHCHECK` so Docker actively tests if the app is working:
```powershell
dockerfile
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD curl -f http://localhost:8080/health || exit 1
```
> Use this script carefully

When three consecutive checks fail, Docker marks the container status as `unhealthy` in `docker ps`, which orchestrators or monitoring scripts can use to trigger alerts or restarts.


> Source:\
[1] [Understanding Docker’s Logging Mechanism: A Practical Use Case, rizan, Medium, 2024](https://medium.com/@qrizan/understanding-dockers-logging-mechanism-a-practical-use-case-7606510c9ce3)\
[2] [View container logs, docker, Docker, 2026](https://docs.docker.com/engine/logging/)\
[3] [
How to Follow Docker Logging Best Practices, MVP Java, Youtube, 2020](https://www.youtube.com/watch?v=TFCua2yj09Y)\
[4] [Docker Logs: stdout, stderr, and Production-Ready Logging Strategies, Maxim Mironjuk, Mironsoft, 2025](https://www.mironsoft.de/en/blog/docker-docker-logs-stdout-stderr-and-production-logging-strategies)\
[5] [How to Handle Error Handling in Docker Entrypoint Scripts, nawazdhandala & mallersjamie, OneUpTime, 2026](https://oneuptime.com/blog/post/2026-02-08-how-to-handle-error-handling-in-docker-entrypoint-scripts/view)\
[6] [Managing Docker Logs and Preventing Log Overflows on Servers, Tejas Nikhar, Dev Community, 2025](https://dev.to/tejastn10/managing-docker-logs-and-preventing-log-overflows-on-servers-2o3p)
