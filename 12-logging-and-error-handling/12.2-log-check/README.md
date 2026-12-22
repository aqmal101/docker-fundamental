# Log Check

#### 1. Check history image.

```powershell
docker history registry.adinusa.id/btacademy/nginx:latest
```
![image](../../images/12/docker_history.png)

#### 2. Run nginx.

```powershell
docker run -dit -p 80:80 --name nginx1 registry.adinusa.id/btacademy/nginx
```
![image](../../images/12/docker_run.png)


#### 3. Check the filesystem on nginx.

```powershell
docker diff nginx1
```
![image](../../images/12/docker_diff.png)

#### 4. Cek Log.

```powershell
docker logs --details nginx1
docker logs --timestamps nginx1
docker logs nginx1
```
![image](../../images/12/docker_logs_details.png)
![image](../../images/12/docker_logs_timestamps.png)
![image](../../images/12/docker_logs.png)