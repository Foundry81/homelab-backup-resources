# Backup Storage Architecture Comparison

Restic repositories can be stored using several different storage architectures. Each presents data to the backup software in a different way, with different operational and security considerations.

This document is a technology comparison, not a vendor or product recommendation.

## At a glance

| Storage type | How the system accesses it | Useful characteristics | Important considerations |
|---|---|---|---|
| Local filesystem | Directly through a mounted filesystem | Simple, low network dependency, predictable access | Often shares a hardware or location failure domain with the host |
| NFS | Network filesystem mount | Common in Linux and NAS environments | Export rules, UID/GID mapping, network availability, mount verification |
| SMB/CIFS | Network filesystem mount | Common in mixed operating-system environments | Authentication, ownership mapping, dialect compatibility; review Restic's Linux CIFS warning |
| Block storage | Operating system sees a block device | Flexible storage presentation for specialized architectures | Requires filesystem and concurrency expertise; not a file share |
| S3-compatible object storage | Object API using buckets and credentials | Scalable object interface; no filesystem mount required | Endpoint compatibility, credentials, request and retrieval costs, object lifecycle behavior |
| Remote filesystem over SSH/SFTP | Remote access through an SSH-based backend | Can use an independently administered remote system | SSH key management, connectivity, server permissions, latency |

## File storage

File storage exposes files and directories through a filesystem interface.

### Local filesystem

A repository can reside on a local disk or directly attached storage. This is usually the simplest arrangement to understand and troubleshoot.

The main architectural question is whether the repository shares a failure domain with the data being protected. A repository on the same physical system may be convenient, but it may not survive loss or compromise of that system.

### NFS

NFS exposes a remote directory tree to a client. On Linux, the share is mounted and accessed through a local path.

NFS is common in Linux-based environments, but permissions and identity mapping matter. The server's export policy and filesystem permissions determine what the client can do.

### SMB/CIFS

SMB also exposes files and directories through a network filesystem. It is widely used in mixed environments and is supported by many NAS systems.

On Linux, mounting generally uses CIFS client utilities. Authentication, dialect compatibility, and ownership presentation need attention.

**Restic caveat:** Restic's documentation warns that using CIFS/SMB shares as repository storage on Linux is not recommended in some circumstances because of compatibility issues with older Linux kernels. Review the current Restic documentation and test the actual client/server combination before choosing this backend.

## Block storage

Block storage presents a device or logical volume to a system. The operating system then manages partitions and filesystems on that device.

Examples of block-storage protocols include iSCSI and NVMe over Fabrics (NVMe-oF). Block storage can be useful in virtualization and specialized infrastructure, but it is not a network file share.

**Do not treat an iSCSI or NVMe-oF target like an ordinary NFS or SMB share.** Multiple systems must not independently mount and write to a conventional filesystem on the same block device unless the filesystem and storage architecture explicitly support coordinated concurrent access. Incorrect use can cause filesystem corruption and data loss.

This series identifies block storage as an architectural option but does not provide deployment instructions.

## Object storage

Object storage exposes objects inside buckets through an API rather than presenting a conventional mounted filesystem.

S3-compatible services are widely supported by backup and other applications. Restic has an S3-compatible backend, but the endpoint, credentials, region, and addressing style must match the service.

TrueNAS 27 includes native S3-compatible object storage as an Early Access feature. TrueNAS documentation explains that each bucket is backed by a dedicated ZFS dataset, allowing ZFS features such as snapshots, replication, quotas, and encryption to apply to the underlying data. Review the current feature status, licensing notes, and application compatibility before relying on it for important backups.

## Storage location is not the same as storage isolation

A repository on a different device is not necessarily isolated from the systems it protects.

Evaluate:

1. Which systems can reach the repository?
2. Which accounts can read, write, or delete repository data?
3. Are repository credentials shared with production systems?
4. Can a compromised source system delete its own backups?
5. Is there another copy with independent access controls?
6. Can the repository be restored if the management host is unavailable?

Encryption protects repository contents from unauthorized reading. It does not prevent an account with sufficient storage permissions from deleting or damaging repository data.

## Further reading

- [Restic: Preparing a new repository and supported backends](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html)
- [TrueNAS 27 Object Storage](https://www.truenas.com/docs/scale/27/shares/s3/)
- [Configuring TrueNAS Object Storage](https://www.truenas.com/docs/scale/27/shares/s3objectstorage/configurings3objectstorage/)
- [TrueNAS 27 release notes](https://www.truenas.com/docs/scale/27/gettingstarted/scalereleasenotes/)
