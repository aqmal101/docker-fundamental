# Running a multi-service app
In most cases, applications do not consist of only one monolithic block, but rather of several application services that work together. When using Docker containers, each application service runs in its own container. When we want to run such a multi-service application, we can, of course, start all the participating containers with the well-known docker container run command, and we have done this in previous chapters. But this is inefficient at best. With the Docker Compose tool, we are given a way to define the application in a declarative way in a file that uses the YAML format.

Let's have a look at the content of a simple **`docker-compose.yml`** file:

```powershell
services:
 web:
    image: palopalepalo/web:1.0
    build: web
    ports:
    - 80:3000
 db:
    image: palopalepalo/db:1.0
    build: db
    volumes:
    - pets-data:/var/lib/postgresql/data

volumes:
 pets-data:
```


> source:  https://github.com/bta-adinusa/practice-docker.git

The lines in the file are explained as follows:

- **`services`**: In this section, we specify the services that make up our application in the services block. In our sample, we have two application services and we call them web and db:

- **`web`**: The web service is using an image called palopalepalo/web:1.0, which, if not already in the image cache, is built from the Dockerfile found in the web folder . The service is also publishing container port 3000 to the host port 80.

- **`db`**: The db service, on the other hand, is using the image name palopalepalo/db:1.0, which is a customized PostgreSQL database. Once again, if the image is not already in the cache, it is built from the Dockerfile found in the db folder . We are mounting a volume called pets-data into the container of the db service.

- **`volumes`**: The volumes used by any of the services have to be declared in this section. In our sample, this is the last section of the file. The first time the application is run, a volume called pets-data will be created by Docker and then, in subsequent runs, if the volume is still there, it will be reused. This could be important when the application, for some reason, crashes and has to be restarted. Then, the previous data is still around and ready to be used by the restarted database service.