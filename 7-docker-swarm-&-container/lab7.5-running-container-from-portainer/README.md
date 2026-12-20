# Lab 7.5 - Running Container from Portainer


#### 1. Access Portainer dashboard
```powershell
http://10.10.10.11:9000
```


#### 2. Running Container

- Select Home -> node02
![select node2](../../images/7/lab7.5/home_node2.png)
- Click Containers -> + Add Container
![add container](../../images/7/lab7.5/click_containers.png)
- Fill the name Column with [username]-web
- Fill the Image Coloumn with nginx:latest
- Click Publish a new network port -> Fill host coloumn 8080 and container coloumn 80
- Node pod-username-node02
- Click Deploy the Container
![deploy container](../../images/7/lab7.5/create_container.png)

#### 3. There will be a notification on the top right side after deploying the container, the results can be seen from the Containers menu.
![container created](../../images/7/lab7.5/create_success.png)

#### 4. We can check the logs from container, Inspect container, Stats Container, Access Console Container From Quick Actions Menu
![quick access](../../images/7/lab7.5/quick_access.png)

#### 5. Access the container
```powershell
http://10.10.10.12:8080
```
![access container](../../images/7/lab7.5/access_container.png)