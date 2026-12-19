# Lab 5.1: Using Docker Compose

> Execute in Node01 and Node02

### Install Compose

#### 1. Download & Install Compose.

```powershell
$ VERSION=$(curl --silent https://api.github.com/repos/docker/compose/releases/latest | jq .name -r)

$ DESTINATION=/usr/bin/docker-compose

$ sudo curl -sL https://github.com/docker/compose/releases/download/${VERSION}/docker-compose-$(uname -s)-$(uname -m) -o $DESTINATION

$ sudo chmod 755 $DESTINATION
```

![Download and install docker compose](../../images/5/lab5.1/compose_install_Node01.png)
![Download and install docker compose](../../images/5/lab5.1/compose_install_Node02.png)

#### 2. Test installation Compose.

```powershell
docker-compose --version
```
![Docker compose version](../../images/5/lab5.1/compose_version_Node01.png)
![Docker compose version](../../images/5/lab5.1/compose_version_Node02.png)

> Execute in Node01

#### 3. Create a directory my_wordpress and go to the directory

```powershell
cd $HOME
mkdir -p latihan/my_wordpress
cd latihan/my_wordpress
```
![Create directory](../../images/5/lab5.1/create_dir.png)


#### 4. create docker-compose file.


```powershell
$ vim docker-compose.yml
```

```powershell
services:
   db:
     image: registry.adinusa.id/btacademy/mysql:5.7
     volumes:
       - dbdata:/var/lib/mysql
     restart: always
     environment:
       MYSQL_ROOT_PASSWORD: somewordpress
       MYSQL_DATABASE: wordpress
       MYSQL_USER: [username]
       MYSQL_PASSWORD: [password]

   wordpress:
     depends_on:
       - db
     image: registry.adinusa.id/btacademy/wordpress:latest
     ports:
       - "8000:80"
     restart: always
     environment:
       WORDPRESS_DB_HOST: db:3306
       WORDPRESS_DB_USER: [username]
       WORDPRESS_DB_PASSWORD: [password]
volumes:
    dbdata:
```

> Change [username] and [password] to the values you want.

![Create docker-compose](../../images/5/lab5.1/docker-compose.yml.png)


#### 5. Run compose.

```powershell
docker-compose up -d
```
![Run compose](../../images/5/lab5.1/docker_compose_up.png)

#### 6. Display the list of containers and test browsing to the wordpress page that has been created

```powershell
docker container ls
```
![Docker container ls](../../images/5/lab5.1/container_ls.png)

![Wordpress](../../images/5/lab5.1/wordpress_setup.png)
![Wordpress](../../images/5/lab5.1/wordpress_login.png)
![Wordpress](../../images/5/lab5.1/wordpress.png)