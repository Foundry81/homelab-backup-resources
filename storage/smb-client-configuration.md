# Linux SMB Client Configuration

This guide covers mounting an existing SMB/CIFS share on Linux so that software can access it through a local filesystem path.

It is a client-side reference. It does not configure the file server, create a share, or establish a complete production security policy.

## Before you begin

Obtain the following from the share administrator:

- Server hostname or IP address.
- Share name.
- Account authorized to access the share.
- Required SMB dialect or security settings, if specified.
- Expected ownership and access permissions.

Use a dedicated account for repository access where practical. Avoid using a general-purpose administrator account.

## Install CIFS utilities

On Debian- and Ubuntu-based systems:

```bash
sudo apt update
sudo apt install cifs-utils
```

Other distributions use different package names and package managers.

## Create a mount point

```bash
sudo mkdir -p /mnt/backups
```

## Create a protected credentials file

Do not place a plaintext password directly in `/etc/fstab`.

Create a credentials file accessible only to root:

```bash
sudo install -m 600 /dev/null /root/.smb-backup-credentials
sudoedit /root/.smb-backup-credentials
```

Add the account details:

```ini
username=backup-service
password=REPLACE_WITH_SECRET
```

If the environment requires a domain or workgroup, add the appropriate `domain=` entry. Protect and back up this credential through an approved secrets-management process. Do not commit it to source control.

## Mount the share temporarily

Example:

```bash
sudo mount -t cifs //192.168.1.100/backups /mnt/backups \
  -o credentials=/root/.smb-backup-credentials,vers=3.1.1
```

The SMB dialect shown is an example, not a universal requirement. Use a dialect supported by both client and server and required by local policy. Do not enable obsolete protocol versions simply to make a connection succeed.

Verify the mount:

```bash
findmnt /mnt/backups
df -h /mnt/backups
```

Test access using the account that will run the backup process:

```bash
sudo -u backupuser test -w /mnt/backups
echo $?
```

The `uid`, `gid`, `file_mode`, and `dir_mode` options can influence how ownership and permissions appear on the Linux client. Their correct values depend on the server's permission model and the local service account. They do not override server-side authorization.

## Persistent mounts with `/etc/fstab`

Illustrative entry:

```fstab
//192.168.1.100/backups /mnt/backups cifs credentials=/root/.smb-backup-credentials,vers=3.1.1,_netdev,nofail 0 0
```

Options in this example:

| Option | Meaning |
|---|---|
| `credentials=` | Reads authentication details from the protected file. |
| `vers=3.1.1` | Requests the specified SMB dialect; confirm compatibility. |
| `_netdev` | Identifies the mount as requiring network connectivity. |
| `nofail` | Allows the system to continue booting if this mount cannot be mounted. |

A systemd automount can also be considered:

```fstab
//192.168.1.100/backups /mnt/backups cifs credentials=/root/.smb-backup-credentials,vers=3.1.1,_netdev,nofail,x-systemd.automount 0 0
```

After editing `/etc/fstab`:

```bash
sudo systemctl daemon-reload
sudo mount -a
findmnt /mnt/backups
```

Do not assume a successful boot means the share mounted successfully. Verify it before a backup job runs.

## Ownership and permissions

SMB permissions are enforced by the server and may be presented differently on the Linux client. Depending on the server and mount configuration, client-side ownership and mode settings may affect how files appear locally.

Check all of the following:

- The SMB account has only the required share and filesystem permissions.
- The backup process can read and write as intended.
- The credentials file is not readable by unprivileged users.
- The credentials are not embedded in shell history, scripts, container images, or source control.
- The mount is present before repository operations begin.

## Restic compatibility note

Restic's documentation includes a caution about using CIFS/SMB shares as repository storage on Linux because of compatibility issues with older Linux kernels. Review the current Restic documentation and test the exact client, kernel, mount, and server combination before adopting SMB as a repository backend.

Do not assume that a share being mountable makes every filesystem workload safe or supported.

## Troubleshooting

Useful commands:

```bash
findmnt /mnt/backups
mount | grep cifs
dmesg | tail -n 50
journalctl -b | grep -i cifs
```

Common causes include:

- Incorrect server or share name.
- Invalid credentials or account restrictions.
- SMB dialect mismatch.
- Server-side share or filesystem permissions.
- Network or firewall problems.
- A credentials file with incorrect ownership or permissions.

## Important operational check

As with NFS, the local mount-point directory remains present if the network share is unavailable. A process may accidentally write to the local filesystem beneath that directory.

Verify the expected remote filesystem is mounted before allowing a backup job to write. Treat a missing mount as a failure.

## Further reading

- [Linux CIFS/SMB mount manual](https://man7.org/linux/man-pages/man8/mount.cifs.8.html)
- [Linux `fstab` manual](https://man7.org/linux/man-pages/man5/fstab.5.html)
- [Restic: Preparing a new repository](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html)
