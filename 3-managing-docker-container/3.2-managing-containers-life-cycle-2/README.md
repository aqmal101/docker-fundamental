# Managing the Life Cycle of Containers - Part 2

## Objectives
After completing this section, students should be able to manage running and stopped containers: list, inspect, stop, kill, restart, and remove containers.

## Managing Containers
Docker provides the following commands to manage containers:

![Container Management Overview](images/3/container-management.png)

### Listing Containers (`docker ps`)
The `docker ps` command is responsible for listing running containers.

| Column | Description |
|--------|-------------|
| **CONTAINER ID** | Each container, when created, gets a container ID, which is a hexadecimal number and looks like an image ID, but is actually unrelated. |
| **IMAGE** | Container image that was used to start the container. |
| **COMMAND** | Command that was executed when the container started. |
| **CREATED** | Date and time the container was started. |
| **STATUS** | Total container uptime, if still running, or time since terminated. |
| **PORTS** | Ports that were exposed by the container or the port forwards, if configured. |
| **NAMES** | The container name. |

Stopped containers are not discarded immediately. Their local file systems and other states are preserved so they can be inspected for post-mortem analysis. Option `-a` lists all containers, including containers that were not discarded yet:

```powershell
ubuntu@ubuntu20:~$ docker ps -a
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                      PORTS               NAMES
2ef4addadf8b        nginx               "/docker-entrypoint.…"   18 hours ago        Exited (137) 18 hours ago                       busy_newton
9aa8f1ff1c03        nginx               "/docker-entrypoint.…"   21 hours ago        Up 21 hours                 80/tcp              my-nginx-container
```

![Listing Containers](images/3/docker-ps.png)

### Inspecting Containers (`docker inspect`)
`docker inspect` is responsible for listing metadata about a running or stopped container. The command produces a JSON output:

```powershell
ubuntu@ubuntu20:~$ docker inspect my-nginx-container
[
    {
        "Id": "9aa8f1ff1c0399cbb24b657de6ce0a078c7ce69dc0c07760664670ea7593aaf3",
        "NetworkSettings": {
            "Networks": {
                "bridge": {
                    "IPAMConfig": null,
                    "Links": null,
                    "Aliases": null,
                    "NetworkID": "9e91a2e58d8a7c21532b0a48bb4d36093a347aa056e85d5b7f3941ff19eeb840",
                    "EndpointID": "9d847b45ad4c55b2c1fbdaa8f44a502f2215f569c08cbcc6599b6ff1c25a2869",
                    "Gateway": "172.17.0.1",
                    "IPAddress": "172.17.0.2",
                    "IPPrefixLen": 16,
                    "IPv6Gateway": "",
                    "GlobalIPv6Address": "",
                    "GlobalIPv6PrefixLen": 0,
                    "MacAddress": "02:42:ac:11:00:02",
                    "DriverOpts": null
                }
            }
        }
    }
]
```

This command allows formatting of the output string using the given Go template with the `-f` option. For example, to retrieve only the IP address, the following command can be executed:

```powershell
ubuntu@ubuntu20:~$ docker inspect -f '{{.Name}} - {{.NetworkSettings.IPAddress }}' $(docker ps -aq)
/busy_newton - 
/my-nginx-container - 172.17.0.2
```

![Inspecting Containers](images/3/docker-inspect.png)

### Stopping Containers (`docker stop`)
`docker stop` is responsible for stopping a running container gracefully:

```powershell
$ docker stop my-nginx-container
```

Using `docker stop` is easier than finding the container start process on the host OS and killing it.

![Stopping Containers](images/3/docker-stop.png)

### Killing Containers (`docker kill`)
`docker kill` is responsible for stopping a running container forcefully:

```powershell
$ docker kill my-nginx-container
```

It is possible to specify the signal with the `-s` option:

```powershell
$ docker kill -s SIGKILL my-nginx-container
```

The following signals are available:

| Signal | Default action | Description |
|--------|---------------|-------------|
| SIGHUP | Terminate process | Terminate line hangup |
| SIGINT | Terminate process | Interrupt program |
| SIGQUIT | Create core image | Quit program |
| SIGABRT | Create core image | Abort program |
| SIGKILL | Terminate process | Kill program |
| SIGTERM | Terminate process | Software termination signal |
| SIGUSR1 | Terminate process | User-defined signal 1 |
| SIGUSR2 | Terminate process | User-defined signal 2 |

![Killing Containers](images/3/docker-kill.png)

### Restarting Containers (`docker restart`)
`docker restart` is responsible for restarting a stopped container:

```powershell
$ docker restart my-nginx-container
```

The `docker restart` command creates a new container with the same container ID, reusing the stopped container state and filesystem.

![Restarting Containers](images/3/docker-restart.png)

### Removing Containers (`docker rm`)
`docker rm` is responsible for deleting a container, discarding its state and filesystem:

```powershell
$ docker rm my-nginx-container
```

It is possible to delete all containers at the same time. The `docker ps` command has the `-q` option that returns only the ID of the containers. This list can be passed to the `docker rm` command:

```powershell
$ docker rm $(docker ps -aq)
```

Before deleting all containers, all running containers must be stopped. It is possible to stop all containers with:

```powershell
$ docker stop $(docker ps -q)
```

> **Note**
> The commands `docker inspect`, `docker stop`, `docker kill`, `docker restart`, and `docker rm` can use the container ID instead of the container name.

![Removing Containers](images/3/docker-rm.png)

## Demonstration: Managing a Container
Follow this guide as the instructor shows how to manage a container.

**Step 1.** Run the following command:

```powershell
$ docker run --name demo-container -d nginx
```

This command will start an nginx container as a daemon.

**Step 2.** List all running containers:

```powershell
$ docker ps
```

**Step 3.** Stop the container with the following command:

```powershell
$ docker stop demo-container
```

**Step 4.** Verify that the container is not running:

```powershell
$ docker ps
```

**Step 5.** Run a new container with the same name:

```powershell
$ docker run --name demo-container -d nginx
```

A conflict error is displayed. Remember that a stopped container is not discarded immediately and their local file systems and other states are preserved so they can be inspected for post-mortem analysis.

**Step 6.** It is possible to list all containers with the following command:

```powershell
$ docker ps -a
```

**Step 7.** Start a new nginx container:

```powershell
$ docker run --name demo-1-nginx -d nginx
```

**Step 8.** An important feature is the ability to list metadata about a running or stopped container. The following command returns the metadata:

```powershell
$ docker inspect demo-1-nginx
```

**Step 9.** It is possible to format and retrieve a specific item from the inspect command. To retrieve the `IPAddress` attribute from the `NetworkSettings` object, use the following command:

```powershell
$ docker inspect -f '{{ .NetworkSettings.IPAddress }}' demo-1-nginx
```

Make a note about the IP address from this container. It will be necessary for a further step.

**Step 10.** Run the following command to access the container bash:

```powershell
$ docker exec -it demo-1-nginx /bin/bash
```

**Step 11.** Create a new HTML file on the container and exit:

```powershell
root@e994cd7b1c5e:/# echo "This is my web nginx1." > /usr/share/nginx/html/adinusa.html
root@e994cd7b1c5e:/# exit
```

**Step 12.** Using the IP address from Step 8, try to access the previously created page:

```powershell
$ curl IP:80/adinusa.html
```

The following output is displayed:

```
 "This is my web nginx1."
```

**Step 13.** It is possible to restart the container with the following command:

```powershell
$ docker restart demo-1-nginx
```

**Step 14.** When the container is restarted, the data is preserved. Verify the IP address from the restarted container and check that the `adinusa` page is still available:

```powershell
$ docker inspect demo-1-nginx | grep IPAddress

$ curl IP:80/adinusa.html
```

**Step 15.** Stop the HTTP container:

```powershell
$ docker stop demo-1-nginx
```

**Step 16.** Start a new HTTP container:

```powershell
$ docker run --name demo-2-nginx -d nginx
```

**Step 17.** Verify the IP address from the new container and check if the `adinusa` page is available:

```powershell
$ docker inspect demo-2-nginx | grep IPAddress

$ curl IP:80/adinusa.html
```

The page is not available because this page was created just for the previous container. New containers will not have the page since the container image did not change.

**Step 18.** In case of a freeze, it is possible to kill a container like any process. The following command will kill a container:

```powershell
$ docker kill demo-2-nginx
```

This command kills the container with the `SIGKILL` signal. It is possible to specify the signal with the `-s` option.

**Step 19.** Containers can be removed, discarding their state and filesystem. It is possible to remove a container by name or by its ID. Remove the `demo-1-nginx` container:

```powershell
$ docker ps -a

$ docker rm demo-1-nginx
```

**Step 20.** It is also possible to remove all containers at the same time. The `-q` option returns the list of container IDs and the `docker rm` accepts a list of IDs to remove all containers:

```powershell
$ docker rm $(docker ps -aq)
```

**Step 21.** Verify that all containers were removed:

```powershell
$ docker ps -a
```

**Step 22.** Clean up the images downloaded by running the following from a terminal window:

```powershell
$ docker rmi nginx
```

OR

```powershell
$ docker image rm nginx
```

This concludes the demonstration.
