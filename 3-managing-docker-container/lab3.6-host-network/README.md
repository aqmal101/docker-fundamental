# Lab 3.6: Host Network

> Execute in Node01

#### 1. Run the container from the nginx image with the network host.

```powershell
$ docker run -itd --network host --name my_nginx registry.adinusa.id/btacademy/nginx
```

![Run container with host network](../../images/3/lab3.6/run_container_host_network.png)

#### 2. Test browsing to localhost.

```powershell
$ curl http://localhost
```

![Test browser](../../images/3/lab3.6/curl.png)

#### 3. Verification IP Address and bound port 80.

```powershell
$ ip add
$ sudo netstat -tulpn | grep :80
```
![Verification IP](../../images/3/lab3.6/ip_list.png)

