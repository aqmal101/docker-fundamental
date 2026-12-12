# LAB 2.1 : Installing Docker

<details>
<summary><h3 style="display: inline;">1. Set Docker's GPG Certificates</h2></summary>

a) Add Docker's official GPG key:

run `sudo apt-get update` and `sudo apt-get install ca-certificates curl`
        <p align="left">
        <img src="../../images/2/lab2.1/get-certificate.png" width="100%" alt="set signed key to configure docker" />
        </p>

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
    <p align="left">
        <img src="../../images/2/lab2.1/install-key.png" width="100%" alt="Setup NAT Network" />
    </p>
c) run `sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc` to download GPG key from Docker repository for Ubuntu and store it at file `/etc/apt/keyrings/docker.asc`

d) run `sudo chmod a+r /etc/apt/keyrings/docker.asc`
to assign read `(r)` right to all `(a)` users for file `/etc/apt/keyrings/docker.asc`

e) add repository to apt sorces

```
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
run the script to create lost of APT repository specialy for Docker that set automatically with **CPU architecture**, **Ubuntu version/codename**, and **official GPC Docker**.

<p align="left">
    <img src="../../images/2/lab2.1/set-signed-key.png" width="100%" alt="Setup NAT Network" />
</p>

f) 
</details>

<details>
<summary><h3 style="display: inline;">2. Install and Display Docker Version</h2></summary>

run script below to install docker and its plugins

```
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
```
<p align="left">
    <img src="../../images/2/lab2.1/get-docker.png" width="100%" alt="Get Docker and Its Plugins" />
</p>

run `docker version` to display installed docker version

<p align="left">
    <img src="../../images/2/lab2.1/docker-version.png" width="100%" alt="Get Docker Version Details" />
</p>

</details>

<details>
<summary><h3 style="display: inline;">3. Display the docker installation details.</h2></summary>

<p align="center">
    <img src="../../images/2/lab2.1/docker-info1.png" width="45%" alt="Get Docker and Its Plugins" />
    <img src="../../images/2/lab2.1/docker-info2.png" width="45%" alt="Get Docker and Its Plugins" />
</p>

</details>

<details>
<summary><h3 style="display: inline;">4. Add User Into Docker Group</h2></summary>
<p align="left">
    <img src="../../images/2/lab2.1/add-user.png" width="100%" alt="Get Docker and Its Plugins" />
</p>

run script above to modify (add) recent $USER (student) to `docker` group and to modifiy access right of file `/var/run/docker.sock` so all users had `access` to `run` and execute file (its also read as `0666` or `-rw-rw-rw`).

</details>

<details>
<summary><h3 style="display: inline;">5. Test the Docker Installation</h2></summary>
<p align="left">
    <img src="../../images/2/lab2.1/docker-test.png" width="100%" alt="Docker Test" />
</p>

the command above is for get and check container image named `hello-world` from registry `registry.adinusa.id/btacademy/hello-world`, then make one container that run on foreground

</details>

<details>
<summary><h3 style="display: inline;">6. Display the Downloaded Image</h2></summary>

<p align="left">
    <img src="../../images/2/lab2.1/display-images.png" width="100%" alt="Display Downloaded Images" />
</p>
</details>

<details>
<summary><h3 style="display: inline;">6. Display All Container (active or exit)</h2></summary>

<p align="left">
    <img src="../../images/2/lab2.1/display-containers.png" width="100%" alt="Display Containers" />
</p>
</details>
