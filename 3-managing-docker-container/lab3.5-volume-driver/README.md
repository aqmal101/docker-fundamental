# Lab 3.4: Volume Driver

> Execute in Node2

> Note: If there is a [username], change it to your username. If there is [X] in the IP is the attendance number.

1. Create directory /share and Create index.html.

```powershell
sudo mkdir /share
sudo chmod 777 /share
echo "Hello Adinusa!" > /share/index.html
```


> Execute in Node1

2. Instal plugin sshfs and set plugin sshfs.

```powershell
docker plugin install --grant-all-permissions vieux/sshfs
docker plugin ls
docker plugin disable [PLUGIN ID]
docker plugin set vieux/sshfs sshkey.source=/home/student/.ssh/
docker plugin enable [PLUGIN ID]
docker plugin ls
```

> Note: Make Sure node01 can ssh passwordless to User student In node02



3. Creating docker volume with driver sshfs.

```powershell
docker volume create --driver vieux/sshfs -o sshcmd=student@10.7.7.20:/share  -o allow_other sshvolume
```


4. Test running container with the volume.

```powershell
docker run -d --name=nginxtest-sshfs -p 8090:80 -v sshvolume:/usr/share/nginx/html registry.adinusa.id/btacademy/nginx:latest
```

5. Test browsing.

```powershell
docker ps
curl http://localhost:8090
```