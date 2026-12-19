# Lab 4.3: Exploring Dockerfile (Quiz)

> Execute in Node01

## Dockerfile (practice 03)

#### 1. Create Directory latihan-quiz01, then enter the directory

![create directory](../../images/4/lab4.3/create_dir.png)


#### 2. Clone repository from https://github.com/bta-adinusa/mywebsite.git


![Clone repository](../../images/4/lab4.3/git_clone.png)

#### 3. Create Dockerfile inside directory latihan-quiz01 with the conditions:
> using image: registry.adinusa.id/btacademy/nginx:latest

```powershell
# use nginx image for web server
FROM registry.adinusa.id/btacademy/nginx:latest

# copy contains of mywebsite to nginx default directory to serve file 
COPY mywebsite /usr/share/nginx/html
```
![dockerfile](../../images/4/lab4.3/dockerfile.png)

#### 4. Create image with name latihan-quiz01-image.
![docker build to create image](../../images/4/lab4.3/docker_build.png)

#### 5. Run container with image latihan-quiz01-image, expose port 80, and named quiz01.
> set port 80 to container and 80 to host

![docker run](../../images/4/lab4.3/docker_run.png)

#### 6. Test browsing, make sure the display is not the nginx default web.
> browing test with 10.10.10.11 (node01 IP) with default port (80)

![browsing test](../../images/4/lab4.3/browsing_test.png)


