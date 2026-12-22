# Docker Storage Drivers
Ideally, very little data is written to a container’s writable layer, and you use Docker volumes to write data. However, some workloads require you to be able to write to the container’s writable layer. This is where storage drivers come in.

Docker supports several different storage drivers, using a pluggable architecture. The storage driver controls how images and containers are stored and managed on your Docker host.

After you have read the storage driver overview, the next step is to choose the best storage driver for your workloads. In making this decision, there are three high-level factors to consider:

If multiple storage drivers are supported in your kernel, Docker has a prioritized list of which storage driver to use if no storage driver is explicitly configured, assuming that the storage driver meets the prerequisites.

Use the storage driver with the best overall performance and stability in the most usual scenarios.

Docker supports the following storage drivers:

- `overlay2` is the preferred storage driver, for all currently supported Linux distributions, and requires no extra configuration.

- `aufs` was the preferred storage driver for Docker 18.06 and older, when running on Ubuntu 14.04 on kernel 3.13 which had no support for overlay2.

- `fuse-overlayfs` is preferred only for running Rootless Docker on a host that does not provide support for rootless overlay2. On Ubuntu and Debian 10, the fuse-overlayfs driver does not need to be used overlay2 works even in rootless mode. See Rootless mode documentation.

- `devicemapper` is supported, but requires direct-lvm for production environments, because loopback-lvm, while zero-configuration, has very poor performance. devicemapper was the recommended storage driver for CentOS and RHEL, as their kernel version did not support overlay2. However, current versions of CentOS and RHEL now have support for overlay2, which is now the recommended driver.

- The `btrfs` and `zfs` storage drivers are used if they are the backing filesystem (the filesystem of the host on which Docker is installed). These filesystems allow for advanced options, such as creating “snapshots”, but require more maintenance and setup. Each of these relies on the backing filesystem being configured correctly.

- The `vfs` storage driver is intended for testing purposes, and for situations where no copy-on-write filesystem can be used. Performance of this storage driver is poor, and is not generally recommended for production use.

Docker’s source code defines the selection order. You can see the order at the source code for Docker Engine 20.10

If you run a different version of Docker, you can use the branch selector at the top of the file viewer to choose a different branch.

Some storage drivers require you to use a specific format for the backing filesystem. If you have external requirements to use a specific backing filesystem, this may limit your choices. See [Supported backing filesystems](https://docs.docker.com/engine/storage/drivers/select-storage-driver/#supported-backing-filesystems).

After you have narrowed down which storage drivers you can choose from, your choice is determined by the characteristics of your workload and the level of stability you need. See Other considerations for help in making the final decision.

> NOTE: Your choice may be limited by your operating system and distribution. For instance, aufs is only supported on Ubuntu and Debian, and may require extra packages to be installed, while btrfs is only supported on SLES, which is only supported with Docker Enterprise. See Support storage drivers per Linux distribution for more information.

## Supported storage drivers per Linux distribution
At a high level, the storage drivers you can use is partially determined by the Docker edition you use.

In addition, Docker does not recommend any configuration that requires you to disable security features of your operating system, such as the need to disable selinux if you use the overlay or overlay2 driver on CentOS.

### Docker Engine - Community
For Docker Engine - Community, only some configurations are tested, and your operating system’s kernel may not support every storage driver. In general, the following configurations work on recent versions of the Linux distribution:



¹) The overlay storage driver is deprecated, and will be removed in a future release. It is recommended that users of the overlay storage driver migrate to overlay2.

²) The devicemapper storage driver is deprecated, and will be removed in a future release. It is recommended that users of the devicemapper storage driver migrate to overlay2.

>**Note** \
>The comparison table above is not applicable for Rootless mode. For the drivers available in Rootless mode, see the Rootless mode documentation.

When possible, overlay2 is the recommended storage driver. When installing Docker for the first time, overlay2 is used by default. Previously, aufs was used by default when available, but this is no longer the case. If you want to use aufs on new installations going forward, you need to explicitly configure it, and you may need to install extra packages, such as linux-image-extra. See aufs.

On existing installations using aufs, it is still used.

When in doubt, the best all-around configuration is to use a modern Linux distribution with a kernel that supports the overlay2 storage driver, and to use Docker volumes for write-heavy workloads instead of relying on writing data to the container’s writable layer.

The vfs storage driver is usually not the best choice. Before using the vfs storage driver, be sure to read about its performance and storage characteristics and limitations.

Expectations for non-recommended storage drivers: Commercial support is not available for Docker Engine - Community, and you can technically use any storage driver that is available for your platform. For instance, you can use btrfs with Docker Engine - Community, even though it is not recommended on any platform for Docker Engine - Community, and you do so at your own risk.

The recommendations in the table above are based on automated regression testing and the configurations that are known to work for a large number of users. If you use a recommended configuration and find a reproducible issue, it is likely to be fixed very quickly. If the driver that you want to use is not recommended according to this table, you can run it at your own risk. You can and should still report any issues you run into. However, such issues have a lower priority than issues encountered when using a recommended configuration.

## Docker Desktop for Mac and Docker Desktop for Windows
Docker Desktop for Mac and Docker Desktop for Windows are intended for development, rather than production. Modifying the storage driver on these platforms is not possible.

## Supported backing filesystems
With regard to Docker, the backing filesystem is the filesystem where `/var/lib/docker/` is located. Some storage drivers only work with specific backing filesystems.


| Storage Driver | Supported Backing Filesystem | Key Characteristics & Primary Use Cases|
| --- | --- | --- |
| overlay2 | ext4, xfs (must have d_type=true / ftype=1), btrfs | Most recommended classic driver for modern Linux distributions. Stable, memory-efficient, and requires minimal configuration. (Note: Fresh installations of Docker Engine 29.0+ now default to containerd snapshotters).|
| fuse-overlayfs | ext4, xfs, btrfs, etc. (via FUSE)	| Specifically used for running Rootless Docker on older Linux kernels (below version 5.11) that do not support overlay2 in rootless mode.|
| btrfs | btrfs (required) | Operates at the block level and supports native snapshot features. Requires a dedicated block device or partition formatted as Btrfs.|
| zfs | zfs (required) | Operates at the block level and suits high-density container workloads (such as PaaS platforms), though it consumes significant amounts of RAM.
| vfs |	Any filesystem (ext4, xfs, btrfs, nfs, etc.) | For testing and debugging only. Does not use CoW; it copies the entire directory for every layer, resulting in poor performance and high disk usage. |
| windowsfilter	| NTFS | The only supported storage driver for running native Windows containers on Windows operating systems. |
| aufs (*Deprecated*) |	ext4, xfs |	Legacy driver formerly used on older Ubuntu/Debian versions before overlay2 gained full mainline support.
| devicemapper (*Deprecated*)	| direct-lvm (production), loop-lvm (testing) | Legacy driver used on older CentOS/RHEL systems. Fully superseded by overlay2. |


## Check current storage driver
The detailed documentation for each individual storage driver details all of the set-up steps to use a given storage driver.

To see what storage driver Docker is currently using, use docker info and look for the Storage Driver line:
```powershell
$ docker info
```
```powershell
Containers: 0
Images: 0
Storage Driver: overlay2
 Backing Filesystem: xfs
<...>
```
OR

```powershell
$ docker info | grep -E "Storage Driver|Backing Filesystem"
```
```powershell
 Storage Driver: overlay2
  Backing Filesystem: extfs
```