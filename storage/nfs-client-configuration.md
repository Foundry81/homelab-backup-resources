# Linux NFS Client Configuration

This guide covers mounting an existing NFS export on a Linux system so that software such as Restic can access a repository directory through the local filesystem.

It is a client-side reference. It does not configure the NAS, create an export, or define a complete production storage policy.

## Before you begin

Confirm these details with the administrator of the NFS server:

- Server hostname or IP address.
- Export path.
- NFS version and transport requirements.
- Which client addresses or networks are permitted.
- Expected UID/GID ownership and permissions.
- Whether the export is intended for read/write access.

Do not assume that a directory being visible over NFS means the client has the correct permissions to write to it.

## Install NFS client utilities

On Debian- and Ubuntu-based systems:

```bash
sudo apt update
sudo apt install nfs-common
```

Other distributions use different package names and package managers. Consult the distribution's documentation.

## Create a mount point

Choose a stable, dedicated path:

```bash
sudo mkdir -p /mnt/backups
```

## Inspect available exports

Where the server permits it, list its advertised exports:

```bash
showmount -e 192.168.1.100
```

Some NFSv4-only configurations do not provide the same export-listing behavior. A failed `showmount` command does not, by itself, prove that the NFS service is unavailable.

## Mount the export temporarily

Example:

```bash
sudo mount -t nfs 192.168.1.100:/volume1/backups /mnt/backups
```

This uses the client's and server's negotiated/default NFS behavior. If your environment requires a particular NFS version or mount option, specify it deliberately, for example:

```bash
sudo mount -t nfs -o vers=4.1 192.168.1.100:/volume1/backups /mnt/backups
```

The correct version depends on server configuration and client support. Do not copy a version number from an example without checking both ends.

Verify the mount:

```bash
findmnt /mnt/backups
df -h /mnt/backups
```

Test access using the same account that will run the backup process:

```bash
sudo -u backupuser test -w /mnt/backups
echo $?
```

A return code of `0` indicates that the test succeeded. Replace `backupuser` with the actual service account, if one is used.

## Persistent mounts with `/etc/fstab`

A basic illustrative entry:

```fstab
192.168.1.100:/volume1/backups /mnt/backups nfs defaults,_netdev,nofail 0 0
```

Options in this example:

| Option | Meaning |
|---|---|
| `defaults` | Uses the filesystem's default mount options. |
| `_netdev` | Identifies the mount as requiring network connectivity. |
| `nofail` | Allows the system to continue booting if this mount cannot be mounted. |

For systems using systemd, an automount can be useful when the network share should be mounted on first access rather than delaying boot:

```fstab
192.168.1.100:/volume1/backups /mnt/backups nfs defaults,_netdev,nofail,x-systemd.automount 0 0
```

After editing `/etc/fstab`, validate the configuration before relying on it:

```bash
sudo systemctl daemon-reload
sudo mount -a
findmnt /mnt/backups
```

An automount changes when the mount is activated; it does not make an unavailable repository safe to use. Backup jobs should still verify that the expected remote filesystem is mounted before writing.

## Permissions and identity mapping

NFS access is affected by server-side export rules, filesystem permissions, and user/group identity mapping. Numeric UID and GID values may matter even when usernames appear identical on two systems.

Before running scheduled backups:

1. Decide which account performs repository operations.
2. Grant that account only the access it needs.
3. Confirm ownership and permissions on the server.
4. Test read and write access as that account.
5. Confirm that the mount is actually present before a backup runs.

Avoid solving permission problems by making the repository world-writable or granting broad administrative access.

## Troubleshooting

Useful commands:

```bash
findmnt /mnt/backups
mount | grep nfs
nfsstat -m
journalctl -b | grep -i nfs
```

Common causes of failure include:

- The export path is incorrect.
- The client address is not permitted by the server.
- The required NFS version is unavailable.
- Network routing or firewall rules prevent access.
- UID/GID mapping or filesystem permissions deny access.
- The mount is absent even though the mount-point directory exists.

## Important operational check

A mount-point directory still exists when its network filesystem is disconnected. A backup process that writes to that bare directory may fill the local filesystem instead of the intended NAS.

Before a scheduled job writes to a network repository, verify that the expected remote filesystem is mounted. Treat an unexpected or missing mount as a backup failure, not as permission to write locally.

## Further reading

- [Linux `mount.nfs` manual](https://man7.org/linux/man-pages/man8/mount.nfs.8.html)
- [Linux `fstab` manual](https://man7.org/linux/man-pages/man5/fstab.5.html)
- [systemd mount options](https://www.freedesktop.org/software/systemd/man/latest/systemd.mount.html)
