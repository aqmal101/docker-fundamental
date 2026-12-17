# Host, Virtual Machine and Container

Containers are an abstracton at the app layer that packages code and dependencies together. Multiple containers can run on the same machine and share the OS kernel with other containers, each running as isolated processes in user space. Containers take up less space than VMs (container images are typically tens of MBs in size), and start almost instantly.

Virtual machines (VMs) are an abstracton of physical hardware turning one server into many servers. he hypervisor allows multple VMs to run on a single machine. Each VM includes a full copy of an operatng system, one or more apps, necessary binaries and libraries - taking up tens of GBs. VMs can also be slow to boot.

## Difference Between VM and Container
Now, let's take a look at the differences between Containers and typical virtual machine environments. The following diagram demonstrates the difference between a dedicated, bare-metal server and a server running virtual machines :

![Dedicated Virtual Machine](../../images/1/dedicated_virtual_machine.png)

As you can see, for a dedicated machine we have three applications, all sharing the same orange software stack. Running virtual machines allow us to run three applications, running two completely different software stacks. The following diagram shows the same orange and green applications running in containers using Docker :

![Containers with Docker](../../images/1/containers.png)

This diagram gives us a lot of insight into the biggest key benefit of Docker, that is, there is no need for a complete operating system every time we need to bring up a new container, which cuts down on the overall size of containers. Since almost all the versions of Linux use the standard kernel models, Docker relies on using the host operating system's Linux kernel for the operating system it was built upon, such as Red Hat, CentOS, and Ubuntu.

For this reason, you can have almost any Linux operating system as your host operating system and be able to layer other Linux-based operating systems on top of the host. Well, that is, your applications are led to believe that a full operating system is actually installed—but in reality, we only install the binaries, such as a package manager and, for example, Apache/PHP and the libraries required to get just enough of an operating system for your applications to run.

For example, in the earlier diagram, we could have Red Hat running for the orange application, and Debian running for the green application, but there would never be a need to actually install Red Hat or Debian on the host. Thus, another benefit of Docker is the size of images when they are created. They are built without the largest piece: the kernel or the operating system. This makes them incredibly small, compact, and easy to ship.