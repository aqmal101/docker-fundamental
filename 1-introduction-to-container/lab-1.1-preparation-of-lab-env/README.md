# Lab 1.1 Preparation of Lab Environment
This guide is intended to independently setup the Docker Fundamental lab environment on a Virtual Box. This training uses 2 virtual machine with detailed specifications as follows.

![Lab Guide Table](../../images/1/lab-guide-table.png)

In this lab environment we use the ``Ubuntu 22.04 OS``, the image has been prepared below. For the specifications above are recommended vm specifications, you can adjust to the performance of your computer. There are 3 networks, namely NAT Network for internet access needs and Host-Only Network for remote VM needs from the Host and internal network used for communication between VM

Here's what you need to do before moving on to the next stage:

1. Download and install VirtualBox version 7 or newer according to the OS you are using.
The latest version of VirtualBox can be found [here](https://www.virtualbox.org/wiki/Downloads).
2. Download image that contains the Ubuntu 22.04 OS and the prepared lab environment.

### Setup NAT Network
1. To create a new **NAT Network**, click **File** menu, select the **Tools** option and select **Network Manager** Option.
2. On the **Network** tab, select **NAT network** menu and select **Create**.
3. Then enter the network ip that will be used **192.168.0.0/24** and click ok.
    <p align="left">
     <img src="../../images/1/nat.png" width="80%" alt="Setup NAT Network" />
    </p>

### Setup Host-Only Network
1. For **Host-Only Network** configuration, select **Host-Only Network** in menu.
2. In **Host-Only Network** Menu on the **Adapter** tab enter **IP 10.10.10.1**, netmask **255.255.255.0**, Disable **DHCP** and then **Apply**.

    <p align="left">
     <img src="../../images/1/host-only.png" width="80%" alt="Setup Host Only" />
    </p>

### Import VM
1. To import a vm, click the **File** menu and select **Import Appliance**...
2. On the **import virtual Appliance** tab, in the **File** column enter the ova file that was downloaded previously, then click **Next**, change the name to **Docker-Node01** then **Finish** and wait for the process.
<!-- ![Import VM](../../images/1/import-image.png) ![Import VM](../../images/1/rename-image.png) -->
<p align="center">
  <img src="../../images/1/import-appliance.png" width="35%" />
  <img src="../../images/1/setting-appliance.png" width="45%" />
</p>


### Clone VM
1. Right-click on the **Docker-Node01** vm and select **Clone**
2. Change the name to **Docker-Node02** and click **Next**
3. In **Clone** Type select **Full Clone** and click **Finish**


### Network Configuration and Hosts Configuration on VM **Docker-Node01**
1. Turn on the vm **Docker-Node01** with click start
2. The console will then open and login
3. Edit `/etc/netplan/50-cloud-init.yaml` replace as below

   <p align="left">
     <img src="../../images/1/lab1/50-cloud-init-yaml-node1.png" width="70%" alt="Konfigurasi 50-cloud-init.yaml" />
   </p>

4. Use the **`sudo netplan apply`** command to apply the latest network configuration, then Verify with the **`ip a`** command.
5. Change **hostname**
6. Map host on `/etc/hosts`


### Network Configuration and Hosts Configuration on VM Docker-Node02
1. Turn on the vm **Docker-Node02** with click start
2. The console will then open and login
3. Edit **`/etc/netplan/50-cloud-init.yaml`** replace as below
    <p align="left">
     <img src="../../images/1/lab1/50-cloud-init-yaml-node2.png" width="70%" alt="Konfigurasi 50-cloud-init.yaml" />
    </p>

4. Use the **`sudo netplan apply`** command to apply the latest network configuration, then Verify with the **`ip a`** command.
5. Change **hostname**
6. Map host on `/etc/hosts`



## Create and Distribute SSH Keygen
_Execute on all nodes_

4. Create a ssh-keygen so you can ssh without a password
    ```
    student@pod-username-node01:~$ ssh-keygen -t rsa
    student@pod-username-node02:~$ ssh-keygen -t rsa
    ```
5. Copy all public key from regular user to all nodes

    ```
    student@pod-username-node01:~$ ssh-copy-id student@pod-username-node01
    student@pod-username-node01:~$ ssh-copy-id student@pod-username-node02

    student@pod-username-node02:~$ ssh-copy-id student@pod-username-node01
    student@pod-username-node02:~$ ssh-copy-id student@pod-username-node02
    ```

6. Check if the host can access without using a password (passwordless).
    ```
    student@pod-username-node01:~$ ssh student@pod-username-node01 "whoami; hostname"
    student@pod-username-node01:~$ ssh student@pod-username-node02 "whoami; hostname"

    student@pod-username-node02:~$ ssh student@pod-username-node01 "whoami; hostname"
    student@pod-username-node02:~$ ssh student@pod-username-node02 "whoami; hostname"
    ```

#### Hints
- make sure you can ssh to all nodes without password (passwordless) from user student to user student.
- make sure you can ping all nodes using the hostname