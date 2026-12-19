# Initializing a Restic Repository

A Restic repository is the storage structure in which Restic maintains backup data, metadata, indexes, and encrypted content. A repository can reside on a local filesystem, a remote filesystem, or a supported object-storage backend.

This guide covers basic initialization examples. It is not a complete guide to deploying Restic or configuring a Backrest instance.

## Before initializing

Decide:

- Which backend will hold the repository.
- The exact repository location or endpoint.
- Which account or service will access it.
- How the repository password will be stored and recovered.
- How the destination will be protected from unauthorized access and deletion.

Make sure the destination is mounted or reachable and that the intended service account has the required permissions.

## Repository password

Restic encrypts repository data. The repository password is required to access it.

**Losing the password can make the repository's data unrecoverable.** Store it in a secure password manager or secrets-management system, independently of the repository itself. Ensure the recovery process is documented and tested.

Restic supports interactive password entry, a password file, a password command, and environment variables. For unattended jobs, use a protected secret-management method appropriate to the environment. Avoid placing secrets directly in shell commands, scripts, container images, or source control.

## Local filesystem repository

Create a repository on a local or already-mounted filesystem:

```bash
restic -r /mnt/backups/restic init
```

Restic prompts for the new repository password and asks for confirmation.

The path must refer to the intended destination. If `/mnt/backups` is supposed to be a network mount, verify that it is mounted before initialization. Otherwise, you may create a repository on the local disk beneath the mount point.

## SFTP repository

Restic supports an SFTP backend. The remote account must be configured for non-interactive access, commonly using SSH public-key authentication, before scheduled jobs can use it.

Example:

```bash
restic -r sftp:backupuser@backup-host:/srv/restic/repository init
```

Confirm the remote path and account permissions before running the command. SFTP paths and server-side filesystem layouts can differ from what an administrator expects.

## S3-compatible object storage

Restic supports S3-compatible services. The exact endpoint, bucket, credentials, region, and addressing requirements depend on the service.

Example using placeholders:

```bash
export AWS_ACCESS_KEY_ID="REPLACE_WITH_ACCESS_KEY"
export AWS_SECRET_ACCESS_KEY="REPLACE_WITH_SECRET_KEY"

restic -r s3:https://s3.example.invalid:9000/restic-backups init
```

This is a syntax illustration, not a ready-to-run endpoint. Replace the endpoint and bucket with values supplied by the storage administrator. Some services require a region or a particular bucket addressing style. Consult the service documentation and Restic's current backend documentation.

For unattended use, do not put real secrets in a script or commit them to a repository. Use a protected credentials file, secret manager, or service-specific mechanism. If running inside a container, ensure credentials are provided securely and are available only to the process that needs them.

## Verify repository access

After initialization, test that Restic can open the repository:

```bash
restic -r /path/to/repository snapshots
```

A newly initialized repository will not contain backup snapshots yet. The command is useful for checking that Restic can authenticate and access the repository.

For an object-storage or remote backend, use the same repository location and authentication configuration that will be used by the backup job.

## Do not initialize an existing repository

`restic init` creates a new repository. It is not a routine check, repair, or reconnect command.

If Restic reports that a repository already exists, stop and verify that you have selected the intended destination. Do not delete repository contents or try to work around the message by initializing a different path without understanding the existing layout.

For an existing repository, use the appropriate Restic commands to inspect and maintain it. Consult the official documentation before attempting repair or recovery operations.

## Multiple repositories

A single Restic repository can contain snapshots from multiple backup runs and sources. A separate repository for every device is not inherently required.

Choose repository boundaries based on operational needs such as access separation, retention, administrative ownership, recovery requirements, and backend limitations.

## Further reading

- [Restic: Preparing a new repository](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html)
- [Restic documentation](https://restic.readthedocs.io/en/stable/)
- [Restic command reference](https://restic.readthedocs.io/en/stable/manual_rest.html)
