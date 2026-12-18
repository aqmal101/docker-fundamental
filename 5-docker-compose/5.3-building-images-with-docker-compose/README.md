# Building images with Docker Compose
Navigate to the practice03 subfolder of the exercise folder and then build the images:

```powershell
$ cd ~/Docker-For-DevOps/exercise/practice03
$ docker-compose build
```

If we enter the preceding command, then the tool will assume that there must be a file in the current directory called docker-compose.yml and it will use that one to run. In our case, this is indeed the case and the tool will build the images.

In your Terminal window, you should see an output similar to this:

```powershell
root@ubuntu20:~/Docker-For-DevOps# docker-compose build 
Building web
Step 1/9 : FROM node:12.10-alpine
12.10-alpine: Pulling from library/node
e7c96db7181b: Already exists
95b3c812425e: Already exists
778b81d0468f: Already exists
28549a15ba3e: Already exists
Digest: sha256:744b156ec2dca0ad8291f80f9093273d45eb85378b6290b2fbbada861cc3ed01
Status: Downloaded newer image for node:12.10-alpine
 ---> ef7d474eab14
Step 2/9 : RUN mkdir /app
 ---> Running in 175624c5eb32
Removing intermediate container 175624c5eb32
 ---> 15f158d2dd62
Step 3/9 : WORKDIR /app
 ---> Running in 5626bfd248a4
Removing intermediate container 5626bfd248a4
 ---> a7c260bb5028
Step 4/9 : COPY package.json /app/
 ---> 8e297fe63c20
Step 5/9 : RUN npm install
 ---> Running in fea27bd8b088
npm notice created a lockfile as package-lock.json. You should commit this file.
npm WARN pets@2.0.0 No repository field.

added 72 packages from 55 contributors and audited 72 packages in 5.465s
found 0 vulnerabilities

Removing intermediate container fea27bd8b088
 ---> bb09c1e47060
Step 6/9 : COPY ./public /app/public
 ---> ec4d77e57ba7
Step 7/9 : COPY ./src /app/src
 ---> 94a332e4d47c
Step 8/9 : EXPOSE 3000
 ---> Running in a15f21001281
Removing intermediate container a15f21001281
 ---> 4d1741aa7ac7
Step 9/9 : CMD node src/server.js
 ---> Running in 2ecf595b2f15
Removing intermediate container 2ecf595b2f15
 ---> 9ffeb0e23988
Successfully built 9ffeb0e23988
Successfully tagged palopalepalo/web:1.0
```

Building the Docker image for the web service

In the preceding screenshot, you can see that `docker-compose` first downloads the base image `node:12`.`12-alpine`, for the web image we're building from Docker Hub. Subsequently, it uses the `Dockerfile` found in the web folder to build the image and names it `palopalepalo/web:1.0`. But this is only the first part; the second part of the output should look similar to this:

```powershell
Building db
Step 1/5 : FROM postgres:12-alpine
12-alpine: Pulling from library/postgres
df20fa9351a1: Already exists
600cd4e17445: Already exists
04c8eedc9a76: Already exists
27e869070ff2: Already exists
a64f75a232e2: Already exists
ee71e22a1c96: Already exists
0ef267de4e32: Already exists
69bfaaa66791: Already exists
Digest: sha256:b49bafad6a2b7cbafdae4f974d9c4c7ff5c6bb7ec98c09db7b156a42a3c57baf
Status: Downloaded newer image for postgres:12-alpine
 ---> 3d77dd9d9dc3
Step 2/5 : COPY init-db.sql /docker-entrypoint-initdb.d/
 ---> 1e296971fa64
Step 3/5 : ENV POSTGRES_USER dockeruser
 ---> Running in 8d5cf6ed47f5
Removing intermediate container 8d5cf6ed47f5
 ---> 968c208ece21
Step 4/5 : ENV POSTGRES_PASSWORD dockerpass
 ---> Running in f7bac4b31ddc
Removing intermediate container f7bac4b31ddc
 ---> 50b5ae16aa0a
Step 5/5 : ENV POSTGRES_DB pets
 ---> Running in 4c54a5fa0e94
Removing intermediate container 4c54a5fa0e94
 ---> 5061eb4cc803
Successfully built 5061eb4cc803
Successfully tagged palopalepalo/db:1.0
```

Building the Docker image for the db service

Here, once again, `docker-compose` pulls the base image, `postgres:12.0-alpine`, from Docker Hub and then uses the `Dockerfile` found in the `db` folder to build the image we call `palopalepalo/db:1.0`.

