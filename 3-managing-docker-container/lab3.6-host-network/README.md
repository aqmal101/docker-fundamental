# Lab 3.6: Host Network

> Execute in Node1

#### 1. Run the container from the nginx image with the network host.

```powershell
docker run -itd --network host --name my_nginx registry.adinusa.id/btacademy/nginx
```

#### 2. Test browsing to localhost.

```powershell
curl http://localhost
```

#### 3. Verification IP Address and bound port 80.

```powershell
ip add
sudo netstat -tulpn | grep :80
```
