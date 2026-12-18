# Scaling a service
Now, let's, for a moment, assume that our sample application has been live on the web and become very successful. Loads of people want to see our cute animal images. So now we're facing a problem since our application has started to slow down. To counteract this problem, we want to run multiple instances of the web service. With Docker Compose, this is readily done.

Running more instances is also called scaling up. We can use this tool to scale our web service up to, say, three instances:

```powershell
$ docker-compose up --scale web=3
```

If we do this, we are in for a surprise. The output will look similar to the following screenshot:

```powershell
root@ubuntu20:~/Docker-For-DevOps/exercise/practice03$ docker-compose up --scale web=3
practice03_db_1 is up-to-date
WARNING: The "web" service specifies a port on the host. If multiple containers for this service are created on a single host, the port will clash.
Starting practice03_web_1 ... done
Creating practice03_web_2 ... error
Creating practice03_web_3 ... error

ERROR: for practice03_web_3  Cannot start service web: driver failed programming external connectivity on endpoint practice03_web_3 (376611b5eddf8c40095e716035ee55fc13c6ba262089bf14421c636241592216): Bind for 0.0.0.0:80 failed: port is already allocated

ERROR: for practice03_web_2  Cannot start service web: driver failed programming external connectivity on endpoint practice03_web_2 (992631eb6f25e950ba941c5ba3f77fcead2bbf540a34d5689e71f76415f6082b): Bind for 0.0.0.0:80 failed: port is already allocated

ERROR: for web  Cannot start service web: driver failed programming external connectivity on endpoint practice03_web_3 (376611b5eddf8c40095e716035ee55fc13c6ba262089bf14421c636241592216): Bind for 0.0.0.0:80 failed: port is already allocated
ERROR: Encountered errors while bringing up the project.
```

The output of docker-compose --scale

The second and third instances of the web service fail to start. The error message tells us why: we cannot use the same host port 80 more than once. When instances 2 and 3 try to start, Docker realizes that port 80 is already taken by the first instance. What can we do? Well, we can just let Docker decide which host port to use for each instance.

If in the ports section of the compose file, we only specify the container port and leave out the host port, then Docker automatically selects an ephemeral port. Let's do exactly this:

#### 1. First, let's tear down the application:
```powershell
$ docker-compose down
```

#### 2. Then, we modify the docker-compose.yml file to look as follows:

```powershell
services:
  web:
    image: palopalepalo/web:1.0
    build: web
    ports:
      - 3000
  db:
    image: palopalepalo/db:1.0
    build: db
    volumes:
      - pets-data:/var/lib/postgresql/data

volumes:
  pets-data:

```

#### 3. Now, we can start the application again and scale it up immediately after that:

```powershell
$ docker-compose up -d
$ docker-compose up -d --scale web=3
Starting practice03_web_1 ... done
Creating practice03_web_2 ... done
Creating practice03_web_3 ... done
```

#### 4. If we now do docker-compose ps, we should see the following screenshot:

```powershell
root@ubuntu20:~/Docker-For-DevOps/exercise/practice03$ docker-compose ps
      Name                    Command               State            Ports         
-----------------------------------------------------------------------------------
practice03_db_1    docker-entrypoint.sh postgres    Up      5432/tcp               
practice03_web_1   docker-entrypoint.sh /bin/ ...   Up      0.0.0.0:32769->3000/tcp
practice03_web_2   docker-entrypoint.sh /bin/ ...   Up      0.0.0.0:32770->3000/tcp
practice03_web_3   docker-entrypoint.sh /bin/ ...   Up      0.0.0.0:32771->3000/tcp
```

The output of docker-compose ps

As we can see, each service has been associated with a different host port. We can try to see whether they work, for example, using curl. Let's test the third instance, practice03_web_3:

```powershell
$ curl -4 localhost:32771
Pets Demo Application
```

> The answer, Pets Demo Application, tells us that, indeed, our application is still working as expected. Try it out for the other two instances to be sure.