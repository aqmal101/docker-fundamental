# Docker Security
There are four major areas to consider when reviewing Docker security:

1. The intrinsic security of the kernel and its support for namespaces and cgroups;

2. The attack surface of the Docker daemon itself;

3. Loopholes in the container configuration profile, either by default, or when customized by users.

4. The “hardening” security features of the kernel and how they interact with containers.