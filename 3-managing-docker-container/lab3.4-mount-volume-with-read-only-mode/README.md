# Lab 3.3: Mount Volume with Read-only Mode

> Execute in Node1

1. Create docker volume

```powershell
docker volume create my-vol
```


2. Display list docker volume.

```powershell
docker volume ls
```


3. Display docker volume details.

```powershell
docker volume inspect my-vol
```


4. Running the container with volume read and write access.

```powershell
docker run -d --name=nginx-rwvol -v my-vol:/usr/share/nginx/html -p 4005:80 registry.adinusa.id/btacademy/nginx:latest
```


5. Display the IP Address of the container.

```powershell
docker inspect nginx-rwvol | jq -r '.[].NetworkSettings.IPAddress'
```


6. Test browsing to IP Address of the container.

```powershell
curl http://172.17.X.X
```


7. Create index.html file and move it to the source volume directory.

```powershell
sudo echo "This is from my-vol source directory" > index.html
sudo mv index.html /var/lib/docker/volumes/my-vol/_data
```


8. Test browsing to IP Address of the container.

```powershell
curl http://172.17.X.X
```


9. Running container with volume read-only access.

```powershell
docker run -d --name=nginx-rovol -v my-vol:/usr/share/nginx/html:ro registry.adinusa.id/btacademy/nginx:latest
```


10. View the nginx-rovol container details and pay attention to the Mode in Mounts section.

```powershell
docker inspect nginx-rovol | jq '.[].Mounts'
```