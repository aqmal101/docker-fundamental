# Lab 4.2: Exploring Dockerfile (Flask Apps)

> Execute in Node01

## Dockerfile (practice 03)

#### 1. If you don't have a Docker ID, register at https://hub.docker.com/signup.

#### 2. Login with Docker ID
```
docker login -u <username>
```
> change <username> with your docker username!

![Login Dockerhub](../../images/4/lab4.2/login_dockerhub.png)


#### 3. Create directory latihan03.
```
cd $HOME
mkdir latihan03
cd latihan03
```

#### 4. Create file flask.

```powershell
$ vim app.py
```

```powershell
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello_world():
    return 'Hey, we have Flask in a Docker container!'


if __name__ == '__main__':
    app.run(debug=True, host='0.0.0.0')
```

#### 5. Create file requirements.txt.

```powershell
$ vi requirements.txt
```

```powershell
Flask==0.10.1
Werkzeug==1.0.0
Jinja2==2.8.1
MarkupSafe==1.1.1
itsdangerous==1.1.0
```

#### 6. Creating Dockerfile.

```powershell
vim Dockerfile
```
```powershell
FROM registry.adinusa.id/btacademy/ubuntu:16.04
RUN mkdir /app
RUN apt-get update -y && \
    apt-get install python-pip python-dev -y

COPY ./requirements.txt /app
COPY . /app

WORKDIR /app
RUN pip install -r requirements.txt

ENTRYPOINT ["python"]
CMD ["app.py"]
```

#### 7. Create image from Dockerfile.

```powershell
$ docker build -t flask-latihan03 .
```

![Build image](../../images/4/lab4.2/docker_build.png)

#### 8. Tag image with docker username.
```powershell
$ docker tag flask-latihan03 [usernamedocker]/flask-latihan03:latest
```

> Change [usernamedocker] with your dockerhub username .



#### 9. Push image to dockerhub.
```powershell
$ docker push [usernamedocker]/flask-latihan03:latest
```
> Change [usernamedocker] with your dockerhub username .

![image push to Dockerhub](../../images/4/lab4.2/docker_push.png)



#### 10. Running the image .
```powershell
$ docker run -d -p 5000:5000 --name flask03 [usernamedocker]/flask-latihan03
```
![docker run image](../../images/4/lab4.2/docker_run.png)


#### 11. Test browsing.
```powershell
$ curl localhost:5000
```
![curl test](../../images/4/lab4.2/curl.png)


