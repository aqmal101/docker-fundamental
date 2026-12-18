# Running an application with Docker Compose
Once we have built our images, we can start the application using Docker Compose:

```powershell
$ docker-compose up
```

The output will show us the application starting. We should see the following:

```powershell
root@ubuntu20:~/Docker-For-DevOps/exercise/practice03$ docker-compose up
Starting practice03_web_1 ... done
Starting practice03_db_1  ... done
Attaching to practice03_web_1, practice03_db_1
db_1   |
db_1   | PostgreSQL Database directory appears to contain a database; Skipping initialization
db_1   |
db_1   | 2020-09-21 06:59:40.930 UTC [1] LOG:  starting PostgreSQL 12.4 on x86_64-pc-linux-musl, compiled by gcc (Alpine 9.3.0) 9.3.0, 64-bit
db_1   | 2020-09-21 06:59:40.934 UTC [1] LOG:  listening on IPv4 address "0.0.0.0", port 5432
db_1   | 2020-09-21 06:59:40.934 UTC [1] LOG:  listening on IPv6 address "::", port 5432
db_1   | 2020-09-21 06:59:40.969 UTC [1] LOG:  listening on Unix socket "/var/run/postgresql/.s.PGSQL.5432"
web_1  | Listening at 0.0.0.0:3000
db_1   | 2020-09-21 06:59:41.045 UTC [21] LOG:  database system was shut down at 2020-09-21 06:58:53 UTC
db_1   | 2020-09-21 06:59:41.062 UTC [1] LOG:  database system is ready to accept connections
```

We can now open a browser tab and navigate to localhost/pet. We should be greeted by a wild animal whose picture we took at the Masai Mara national park in Kenya:

![asasa](./)

The sample application in the browser
Refresh the browser a few times to see other cat images. The application selects the current image randomly from a set of 12 images whose URLs are stored in the database.

As the application is running in interactive mode and, thus, the Terminal where we ran Docker Compose is blocked, we can cancel the application by pressing Ctrl + C. If we do so, we will see the following:

```powershell
^CGracefully stopping... (press Ctrl+C again to force)
Stopping practice03_web_1 ... 
Stopping practice03_db_1  ... 
Stopping practice03_web_1 ... done
Stopping practice03_db_1  ... done
```

> We will notice that the database and the web services stop immediately. Sometimes, though, some services will take about 10 seconds to do so. The reason for this is that the database and the web service listen to, and react to, the SIGTERM signal sent by Docker while other services might not, and so Docker kills them after a predefined timeout interval of 10 seconds.

We can also run the application in the background. All containers will run as daemons. For this, we just need to use the -d parameter, as shown in the following code:

```powershell
$ docker-compose up -d
```

Docker Compose offers us many more commands than just up. We can use the tool to list all services that are part of the application:

```powershell
root@ubuntu20:~/Docker-For-DevOps/exercise/practice03$ docker-compose ps 
      Name                    Command               State          Ports        
--------------------------------------------------------------------------------
practice03_db_1    docker-entrypoint.sh postgres    Up      5432/tcp            
practice03_web_1   docker-entrypoint.sh /bin/ ...   Up      0.0.0.0:80->3000/tcp
```

Output of docker-compose ps

This command is similar to docker container ls, with the only difference being that docker-compose only lists containers or services that are part of the application.

To stop and clean up the application, we use the docker-compose down command:

```powershell
$ docker-compose down
Stopping practice03_web_1 ... done
Stopping practice03_db_1  ... done
Removing practice03_web_1 ... done
Removing practice03_db_1  ... done
Removing network practice03_default
```

If we also want to remove the volume for the database, then we can use the following command:

```powershell
$ docker volume rm practice03_pets-data
```

Alternatively, instead of using the two commands, docker-compose down and docker volume rm , we can combine them into a single command:

```powershell
$ docker-compose down -v
```

> Here, the argument -v (or --volumes) removes named volumes declared in the volumes section of the compose file and anonymous volumes attached to containers.

Why is there a practice03 prefix in the name of the volume? In the docker-compose.yml file, we have called the volume to use pets-data. But, as we have already mentioned, Docker Compose prefixes all names with the name of the parent folder of the docker-compose.yml file plus an underscore. In this case, the parent folder is called practice03. If you don't like this approach, you can define a project name explicitly, for example, as follows:

```powershell
$ docker-compose -p my-app up
```

> which uses a project name my-app for the application to run under.