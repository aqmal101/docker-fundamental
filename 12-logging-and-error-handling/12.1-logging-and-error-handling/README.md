# Logging and Error Handling
By default, docker logs or docker service logs shows the command’s output just as it would appear if you ran the command interactively in a terminal. UNIX and Linux commands typically open three I/O streams when they run, called `STDIN`, `STDOUT`, and `STDERR`. `STDIN` is the command’s input stream, which may include input from the keyboard or input from another command. `STDOUT` is usually a command’s normal output, and `STDERR` is typically used to output error messages. By default, docker logs shows the command’s `STDOUT` and `STDERR`. To read more about I/O and Linux, see the Linux Documentation Project article on I/O redirection.

In some cases, docker logs may not show useful information unless you take additional steps.

If you use a logging driver which sends logs to a file, an external host, a database, or another logging back-end, docker logs may not show useful information.

If your image runs a non-interactive process such as a web server or a database, that application may send its output to log files instead of `STDOUT` and `STDERR`.

In the first case, your logs are processed in other ways and you may choose not to use docker logs. In the second case, the official nginx image shows one workaround, and the official Apache httpd image shows another.

The official nginx image creates a symbolic link from `/var/log/nginx/access.log` to `/dev/stdout`, and creates another symbolic link from `/var/log/nginx/error.log` to `/dev/stderr`, overwriting the log files and causing logs to be sent to the relevant special device instead. See the Dockerfile.

The official httpd driver changes the httpd application’s configuration to write its normal output directly to `/proc/self/fd/1` (which is `STDOUT`) and its errors to `/proc/self/fd/2` (which is `STDERR`).

## Example logs
```powershell
$ docker run --name test -d busybox sh \
> -c "while true; do $(echo date); sleep 1; done"
Unable to find image 'busybox:latest' locally
latest: Pulling from library/busybox
0fbb91084aa0: Pull complete
Digest: sha256:850f8d5ddea5167d5818f023fbbf809d9dcffc9d3c844e597e26b27b401ab7d5
Status: Downloaded newer image for busybox:latest
8b70db67a85c33409433f30bebad7efdfb064129d804c61f8870a559e7d33c1c
$ date
Tue Dec 22 06:11:58 UTC 2026
$ docker logs -f --until=2s test
Tue Dec 22 06:11:35 UTC 2026
Tue Dec 22 06:11:36 UTC 2026
Tue Dec 22 06:11:37 UTC 2026
Tue Dec 22 06:11:38 UTC 2026
Tue Dec 22 06:11:39 UTC 2026
Tue Dec 22 06:11:40 UTC 2026
...
```