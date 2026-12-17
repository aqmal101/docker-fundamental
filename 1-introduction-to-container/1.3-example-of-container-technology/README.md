# Example of Containerized Technology

## What is Docker?

Docker is an open platform for developing, shipping, and running applications. It lets you separate your applications from your infrastructure so you can deliver software quickly. By applying Docker's approach to shipping, testing, and deploying code, you can significantly reduce the delay between writing code and running it in production.

## The Docker platform

Docker lets you package and run applications in loosely isolated environments called containers. The isolation and security it provides allow you to run many containers on a single host. Containers are lightweight and include everything needed to run the application, so you don't have to rely on what's installed on the host. You can easily share containers and be confident everyone gets the same one that works the same way.

Docker provides tooling and a platform to manage the lifecycle of your containers:

- Develop your application and its supporting components using containers.
- The container becomes the unit for distributing and testing your application.
- When you're ready, deploy your application into production as a container or an orchestrated service — the same whether you're on-premises, in the cloud, or using a hybrid model.

![Docker](../../images/1/docker.png)

## What is Podman?

Podman is a daemonless, open-source, Linux-native tool for finding, running, building, sharing, and deploying applications using Open Containers Initiative (OCI) containers and container images. It provides a command-line interface familiar to anyone who has used the Docker Container Engine — most users can simply alias Docker to Podman (`alias docker=podman`). Like other common container engines (Docker, CRI-O, containerd), Podman relies on an OCI-compliant container runtime (runc, crun, runv, etc.) to interface with the operating system and create running containers, making containers created by Podman nearly indistinguishable from those created by Docker.

Podman containers can run as root or as a non-privileged user. Podman manages the entire container ecosystem — pods, containers, container images, and container volumes — using the libpod library. It specializes in commands and functions for maintaining and modifying OCI container images, such as pulling and tagging, and lets you create, run, and maintain those containers and images in production.

There is a RESTful API to manage containers, plus a remote Podman client for Linux, Mac, and Windows. The RESTful service is Linux-only.

![Podman](../../images/1/podman.png)

## What is LXC?

LXC is a userspace interface to the Linux kernel's containment features. Through a powerful API and simple tools, it lets Linux users easily create and manage system or application containers.

### Features

Current LXC uses the following kernel features to contain processes:

- Kernel namespaces (ipc, uts, mount, pid, network, and user)
- AppArmor and SELinux profiles
- Seccomp policies
- Chroots (using pivot_root)
- Kernel capabilities
- Control groups (cgroups)

LXC containers are often seen as a middle ground between a chroot and a full virtual machine. The goal of LXC is to create an environment as close as possible to a standard Linux installation without needing a separate kernel.

![LXC](../../images/1/lxc.png)

### Components

LXC is made up of several separate components:

- The liblxc library
- Language bindings for the API: python3, lua, Go, ruby, Haskell
- A set of standard tools to control containers
- Distribution container templates

## What is LXD?

LXD is a next-generation system container and virtual machine manager offering a unified experience around full Linux systems running in containers or virtual machines.

It's image-based and provides images for a wide range of Linux distributions, with flexibility and scalability for many use cases. It supports storage backends ranging from a single machine to a full server rack, along with various network types.

When using LXD, you manage your instances (containers and VMs) with a simple command-line tool, directly through the REST API, or via third-party tools and integrations. LXD implements a single REST API for both local and remote use.

The LXD project was founded and is currently led by Canonical Ltd., with contributions from a range of individuals and organizations.

![LXD](../../images/1/lxd.png)
