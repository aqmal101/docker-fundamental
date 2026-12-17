# LAB 2.1 : Installing Docker

#### 1. Set Docker's GPG Certificates

a) Add Docker's official GPG key:

run `sudo apt-get update` and `sudo apt-get install ca-certificates curl`

![Get Certificate](../../images/2/lab2.1/get-certificate.png)

#### Note:
There is error while run `apt-get install ca-certificates curl` Error massage :

```
E: Could not get lock /var/lib/dpkg/lock-frontend. It is held by process 10991 (unattended-upgr)
N: Be aware that removing the lock file is not a solution and may break your system.
E: Unable to acquire the dpkg frontend lock (/var/lib/dpkg/lock-frontend), is another process using it?
```

its happen because background automatic update ``(unattended-upgr dengan PID 10991)`` is using lock dpkg. `apt` warn to do not force delete locked file they note to wait the process done or temporarily halt the `unattended-upgrades` service when is urgent.

#### Solution: 
1. run ``ps -fp 18991`` to display full format information about process with PID `18991`.
2. run ``sudo lsof /var/lib/dpkg/lock-frontend`` to display list of process that open or lock file `/var/lib/dpkg/lock-frontend`. information display `cmd name`, `Process ID`, `user`, and `access type`.
3. run ``sudo systemctl stop unattend-upgrades`` to stop process named _unatend-upgrades_.
4. run ``sudo fuser -v /var/lib/dpkg/lock-frontend`` to display information about process that lock file `/var/lib/dpkg/lock-frontend`. 
5. run ``sudo dpkg --configure -a`` again to check running proces that distrub installation.
6. run `sudo apt-get update` again.

b) run `sudo install -m 0755 -d /etc/apt/keyrings` to create directory `/etc/apt/keyrings` with access right `0755 (drwxr-xr-x)` and owned by `root:root` to store GPG keyrings

![Install Key](../../images/2/lab2.1/install-key.png)

c) run `sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc` to download GPG key from Docker repository for Ubuntu and store it at file `/etc/apt/keyrings/docker.asc`

d) run `sudo chmod a+r /etc/apt/keyrings/docker.asc`
to assign read `(r)` right to all `(a)` users for file `/etc/apt/keyrings/docker.asc`

e) add repository to apt sorces

```powershell
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

run the script to create lost of APT repository specialy for Docker that set automatically with **CPU architecture**, **Ubuntu version/codename**, and **official GPC Docker**.

![Set Signed Key](../../images/2/lab2.1/set-signed-key.png)

#### 2. Install and Display Docker Version

run script below to install docker and its plugins

```powershell
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
```

![Get Docker and Its Plugins](../../images/2/lab2.1/get-docker.png)

run `docker version` to display installed docker version

![Docker Version Details](../../images/2/lab2.1/docker-version.png)

#### 3. Display the docker installation details.

![Docker Info 1](../../images/2/lab2.1/docker-info1.png)
![Docker Info 2](../../images/2/lab2.1/docker-info2.png)

#### 4. Add User Into Docker Group

![Add User to Docker Group](../../images/2/lab2.1/add-user.png)

run script above to modify (add) recent $USER (student) to `docker` group and to modifiy access right of file `/var/run/docker.sock` so all users had `access` to `run` and execute file (its also read as `0666` or `-rw-rw-rw`).

#### 5. Test the Docker Installation

![Docker Test](../../images/2/lab2.1/docker-test.png)

the command above is for get and check container image named `hello-world` from registry `registry.adinusa.id/btacademy/hello-world`, then make one container that run on foreground

#### 6. Display the Downloaded Image

![Display Downloaded Images](../../images/2/lab2.1/display-images.png)

#### 7. Display All Container (active or exit)

![Display Containers](../../images/2/lab2.1/display-containers.png)
