# Lab 7.6 -Build and Push Image from Portainer


#### 1. Create Image From Dockerfile

- Cick Menu Image -> + Build a new Image
![image](../../images/7/lab7.6/build_new_image.png)
- Fill name column with {username adinusa}/nginx:lab76
- Select build method to Web Editor
![image](../../images/7/lab7.6/name_method.png)
- Create Dockerfile
    ```powershell
    FROM registry.adinusa.id/btacademy/nginx:latest
    ARG USERNAME={username adinusa}
    RUN echo "nginx running on image $USERNAME/nginx:lab76" > /usr/share/nginx/html/index.html
    EXPOSE 80
- > Note: fill username without {}
- Deployment to pod-username-node01
![image](../../images/7/lab7.6/name_method.png)
- Click Build the image -> see the output
![image](../../images/7/lab7.6/output.png)
- Check the image in menu Images

#### 2. Push Image to Docker Hub

- Click menu Registries -> Add registry
![image](../../images/7/lab7.6/add_new_registry.png)
- In menu registry provider -> Select DockerHub
    1. Name: repo-{username adinusa}
    2. Username: {username docker}
    3. Password: {password docker}, 
    see [Create a Personal Access Token (PAT)](#create-a-personal-access-token-pat)
    demo only :
`dckr_pat_MFuFfEzGOcWAXtS68pBlyNh029U`
- Click **Add Registry**

![image](../../images/7/lab7.6/dockerhub_details.png)
> For information on how to generate a DockerHub Access Token, follow the [dockerhub access token](https://docs.docker.com/security/access-tokens/#pats)


- Back to Images, Open the previously created image
![image](../../images/7/lab7.6/images.png)
- in Registry column select repo-username adinusa (aqmal101)
- In Image column fill with `aqmal101/nginx:lab76` -> Click Tag
- Select Push to Registry
![image](../../images/7/lab7.6/image_details.png)
- Check the image if already pushed in docker hub dashboard / try to pull the image
![image](../../images/7/lab7.6/repositories.png)
![image](../../images/7/lab7.6/image_nginx.png)

---
# Additional Information
## Create a Personal Access Token (PAT)
When you create a PAT, you choose one repository permission and whether the token can use Cloud Sandboxes. You can combine these to fit the task. For example, a token can use Cloud Sandboxes with no repository access, or it can push images and use Cloud Sandboxes. To create a PAT:

1. Sign in to Docker Home.
2. Select your avatar in the top-right corner, then select Account settings.
3. Select Personal access tokens.
4. Select Generate new token.
5. Configure your token, use scope `Repo Read, Write, Delete, Cloud Sandboxes` so user can push images
6. Select Generate. 
> Copy the token and save it. Docker shows the token once and doesn't store it. You can't retrieve it after you leave the page.

