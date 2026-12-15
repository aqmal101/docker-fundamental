# Lab 3.5: Default Bridge Network

> Execute in Node1

Display a list of networks on the current docker network.

```powershell
sudo docker network ls
```

Run 2 alpine container running ash shell.

```powershell
docker run -dit --name alpine1 registry.adinusa.id/btacademy/alpine ash
docker run -dit --name alpine2 registry.adinusa.id/btacademy/alpine ash
docker container ls
```


Create a new docker network and attach it to the alpine1 container.

```powershell
docker network create --driver bridge bridge1
docker network connect bridge1 alpine1
```


Check the IP address of the alpine2 container.

```powershell
docker inspect alpine2  | jq -r '.[].NetworkSettings.Networks.bridge.IPAddress'
```


Access to alpine1 container.

```powershell
docker exec -it alpine1 sh
```


Display the IP address of container alpine1.

```powershell
ip add
```


Ping test to the internet on container alpine1 (Success).

```powershell
ping -c 3 8.8.8.8
```


Ping test to IP Address of alpine2 container (Success).

```powershell
ping -c 3 172.17.X.X
```


Ping test to name of alpine2 container (failed).

```powershell
ping -c 3 alpine2
```

Exit from container alpine1 CTRL + D.


Add network bridge1 to container alpine2.

```powershell
docker network connect bridge1 alpine2
```

Access to alpine1 container.

```powershell
docker exec -it alpine1 sh
```


Ping test using domain (success).
```powershell
ping -c 3 alpine2
```

Exit from container alpine1 Press Ctrl+D.