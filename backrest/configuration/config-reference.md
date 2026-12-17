# Backrest Configuration Reference

# Backrest Configuration Reference

Backrest provides a web interface for managing Restic repositories, backup plans, schedules, retention policies, and repository maintenance.

Once installed, most configuration can be managed through the Backrest web interface. Understanding how these components fit together, where configuration is stored, and which settings matter for recovery makes ongoing administration considerably easier.

This guide covers the primary configuration components and their relationships, independent of whether Backrest is deployed using Docker or installed directly on a host.

## 1\. Understanding Backrest Configuration

Backrest configuration is organized around three primary components:

**Instance**

The Backrest installation itself. This includes instance identification, authentication, and application-level settings.

**Repositories**

A repository represents a Restic backup destination. It contains the information Backrest needs to access and manage the repository, including its location, encryption credentials, and storage-provider settings.

**Backup Plans**

A backup plan defines what data is protected, where it is stored, how frequently backups run, and how long snapshots are retained.

The relationship is straightforward:

- An instance manages one or more repositories.
- A repository can be associated with multiple backup plans.
- Each backup plan defines its own backup sources, schedule, and retention policy.

## 2\. Instance Configuration

Instance configuration establishes the identity and basic operating parameters of a Backrest installation.

### Instance ID

Every Backrest installation has a unique instance identifier.

This identifier helps distinguish snapshots created by different Backrest instances.

Choose a meaningful identifier during initial setup. The instance ID cannot be changed through the normal user interface after setup.

Examples:

- `homeserver`
- `nas-backup`
- `proxmox-backup`

### Authentication

Backrest supports built-in authentication using a username and password.

During initial setup, create an administrative account.

Authentication can also be disabled in appropriate environments, such as a local-only installation or one protected by an independently authenticated reverse proxy.

Disabling Backrest authentication should never be treated as a substitute for network access controls.

If Backrest is accessible beyond the local host, ensure that access is protected.

### Network Access

Backrest listens on port `9898` by default.

The listening address can be configured using the `BACKREST_PORT` environment variable.

For example:

```bash
BACKREST_PORT=127.0.0.1:9898
```

This restricts access to the local host.

Alternatively:

```bash
BACKREST_PORT=0.0.0.0:9898
```

This listens on all available network interfaces.

Listening on all interfaces does not automatically provide authentication, encryption, or network protection. Consider your firewall rules and reverse proxy configuration before exposing the service.

## 3\. Repository Configuration

A repository is the destination where Restic stores backup snapshots.

Backrest supports existing Restic repositories as well as the creation of new repositories.

When adding a repository, you will configure several properties.

### Repository Name

Choose a descriptive name that identifies the repository.

Examples:

- `local-backups`
- `offsite-b2`
- `nas-restic`
- `proxmox-repository`

Repository identifiers should be chosen carefully because they cannot be changed through the normal interface after creation.

### Repository URI

The URI identifies the repository location.

Restic supports several storage backends, including local storage, SFTP, Amazon S3-compatible storage, Backblaze B2, Google Cloud Storage, and Azure.

Examples:

| Storage | Example URI |
| --- | --- |
| Local | `/mnt/backups/restic` |
| SFTP | `sftp:user@server:/backups/restic` |
| Backblaze B2 | `b2:bucket-name:/backups` |
| Amazon S3 | `s3:bucket-name:/backups` |
| Rclone | `rclone:remote:backups` |

These examples illustrate common URI formats. Consult the Restic documentation for backend-specific requirements.

For Docker deployments, remember that repository paths must be accessible from inside the container. A host directory mounted at `/repos` is referenced using its container-side path.

### Repository Password

Restic encrypts repository contents using a repository password.

This password is essential for accessing and restoring backups.

Losing the repository password can make the backup data permanently inaccessible, even if the repository itself remains intact.

Store repository passwords in a secure password manager or another protected credential store.

### Environment Variables

Remote storage providers frequently require additional credentials.

Backrest allows repository-specific environment variables to be configured and passed to Restic during operations.

Examples include:

| Provider | Environment Variable |
| --- | --- |
| AWS S3 | `AWS_ACCESS_KEY_ID` |
| AWS S3 | `AWS_SECRET_ACCESS_KEY` |
| Backblaze B2 | `B2_ACCOUNT_ID` |
| Backblaze B2 | `B2_ACCOUNT_KEY` |
| Google Cloud | `GOOGLE_PROJECT_ID` |
| Google Cloud | `GOOGLE_APPLICATION_CREDENTIALS` |

Use the minimum permissions necessary for the repository's intended operations.

Avoid embedding credentials in scripts, documentation, or publicly accessible configuration files.

### Repository Flags

Additional Restic command-line flags can be configured for individual repositories.

These provide access to options that are not necessarily exposed as separate interface controls.

Examples include bandwidth limits and backend-specific options.

Use these carefully. Incorrect flags can affect repository access, performance, or backup behavior.

## 4\. Backup Plan Configuration

A backup plan defines the actual backup workload.

Each plan is associated with a repository and establishes what gets backed up, when backups run, and how snapshots are retained.

### Plan Name

Choose a descriptive name that communicates the purpose of the backup.

Examples:

- `system-config`
- `user-data`
- `virtual-machines`
- `application-data`

Plan identifiers should be considered permanent once created.

### Repository Assignment

Every backup plan must be associated with a repository.

A repository can serve multiple plans, allowing different workloads to share a backup destination while maintaining independent schedules and retention policies.

Remember that sharing a repository also means sharing its available storage capacity and operational characteristics.

### Backup Paths

Specify the files and directories that should be included in the backup.

For example:

```bash
/etc
/home
/var/lib/docker/volumes
/opt
```

The paths must be accessible to the Backrest process.

In container deployments, this means the source directories must first be mounted into the container.

A path that exists on the Docker host but is not mounted into Backrest cannot be backed up by that container.

### Exclusions

Exclusions prevent unwanted files and directories from being included in backups.

Examples might include:

```bash
**/node_modules/**
**/.cache/**
**/tmp/**
```

Exclusion patterns should be tested against the actual directory structure.

Be particularly careful when excluding application data, databases, virtual machine storage, or configuration directories. An overly broad exclusion can silently remove important recovery data from your backup set.

### Scheduling

Backrest supports several scheduling methods.

**Cron expressions**

Cron provides precise scheduling.

For example:

```bash
0 2 * * *
```

Runs daily at 2:00 AM.

**Interval scheduling**

Backups can also run at defined hourly or daily intervals.

**Clock selection**

Backrest provides clock options that determine how schedules are interpreted:

- Local: Uses local wall-clock time.
- UTC: Uses Coordinated Universal Time.
- Last Run Time: Schedules relative to the previous execution.

For infrequent operations, Last Run Time can help prevent missed executions from creating unexpected scheduling gaps.

Consider backup frequency in relation to your recovery point objectives (RPO).

A backup running every 24 hours means that a failure could result in losing up to approximately 24 hours of changes.

### Retention Policies

Retention determines how long snapshots are preserved.

Backrest supports count-based and time-based retention policies.

Examples:

**Count-based retention**

Keep the most recent 14 snapshots.

**Time-based retention**

Keep snapshots according to defined intervals:

- 24 hourly snapshots
- 14 daily snapshots
- 8 weekly snapshots
- 12 monthly snapshots

Retention policies should reflect recovery requirements rather than simply minimizing storage consumption.

Remember that retention policies eventually remove older recovery points. Make sure your policy provides sufficient historical coverage before enabling automated cleanup.

## 5\. Repository Maintenance

Backrest can schedule maintenance operations to manage repository storage and verify backup integrity.

These operations are configured at the repository level rather than independently within each backup plan.

### Prune

Restic prune removes repository data that is no longer referenced by retained snapshots.

This is how storage space is reclaimed after snapshots have been forgotten or removed.

Pruning can involve substantial repository activity, particularly for large repositories.

Consider scheduling it during periods of lower storage activity.

### Check

Restic check verifies repository integrity.

This helps identify problems with repository metadata and stored data.

Backrest supports configurable check scheduling and the percentage of repository data read during verification.

A full data read can be expensive for large remote repositories, particularly when storage providers charge for data retrieval.

A partial check may be appropriate for routine verification, supplemented by more comprehensive checks periodically.

### Maintenance Scheduling

Prune and Check operations have independent schedules.

Avoid scheduling maintenance more frequently than necessary.

Consider repository size, available bandwidth, storage costs, and the frequency of backup operations when selecting maintenance intervals.

## 6\. Configuration Storage and Recovery

Your Backrest configuration is itself an important recovery asset.

It contains information about your instance, repositories, backup plans, authentication, and associated credentials.

On Linux and macOS, the default configuration location is:

```bash
~/.config/backrest/config.json
```

If `XDG_CONFIG_HOME` is defined, Backrest uses that location instead.

On Windows:

```bash
%appdata%\backrest\config.json
```

The location can also be overridden using `BACKREST_CONFIG`.

### Protecting Your Configuration

Back up the configuration file whenever repository definitions, credentials, or backup plans change.

Store a protected copy somewhere independent of the Backrest installation.

Remember that the configuration may contain repository passwords and other sensitive credentials.

Treat it as a credential-bearing file:

- Restrict filesystem permissions.
- Use encrypted storage for backup copies.
- Avoid committing it to public source repositories.
- Ensure access is limited to authorized administrators.

You should also retain independent copies of repository passwords and storage-provider credentials.

### Recovering a Backrest Installation

If the Backrest host fails, a replacement installation can be configured using the saved configuration file.

A basic recovery process is:

1. Install Backrest on the replacement system.
2. Restore the saved configuration file to the appropriate location.
3. Ensure repository storage locations and credentials are accessible.
4. Start or restart Backrest.
5. Verify that repositories are accessible.
6. Reindex existing snapshots where necessary.
7. Confirm that backup plans and schedules are operating correctly.

For Docker deployments, make sure the replacement container has access to the same repository locations through its volume mappings.

The Backrest operation history and application data are separate from the configuration itself. Rebuilding an installation may not preserve historical application logs, but the Restic snapshots remain available in their repositories.

**Important:** Test this recovery process before depending on it. A configuration backup that has never been used to rebuild an installation is an assumption, not a verified recovery procedure.

## 7\. Advanced Configuration: Declarative External Configuration

Backrest also supports declarative configuration through an external JSON file.

This feature is particularly useful for administrators managing multiple Backrest installations or deploying infrastructure through tools such as Ansible, Terraform, NixOS, and Kubernetes.

External configuration can define:

- Instance settings
- Authentication
- Repository definitions
- Backup plans
- Repository credentials
- Multihost synchronization settings

Enable this functionality using:

```bash
BACKREST_EXTERNAL_CONFIG=/path/to/external-config.json
```

Alternatively, the path can be supplied using the `--external-config` command-line option.

In this mode, the external configuration becomes authoritative for the fields it defines. The Backrest interface becomes read-only for those configuration elements.

Operational activities such as running backups, restoring files, and inspecting repository snapshots remain available.

Backrest also supports secret references through environment variables and files, helping prevent sensitive credentials from being embedded directly in configuration management files.

For example:

```json
{
  "repos": [
    {
      "id": "offsite-backup",
      "uri": "b2:my-backup-bucket:/backups",
      "password": "${file:/run/secrets/repo-password}"
    }
  ]
}
```

External configuration is an advanced feature. Most individual installations can be managed entirely through the standard Backrest interface.

Refer to the official Declarative External Configuration documentation before implementing this approach.

## 8\. Docker and Bare-Metal Considerations

The application configuration is largely the same regardless of deployment method.

However, the environment in which Backrest executes affects how paths, credentials, and persistent storage are handled.

**Docker deployments**

- Backup source directories must be mounted into the container.
- Local repository paths must resolve inside the container.
- Configuration and data directories should use persistent storage.
- Remote storage credentials must be available to the container.
- File permissions must permit Backrest to read the intended backup sources.

**Bare-metal deployments**

- Backrest runs under the permissions of its service account.
- Backup source directories must be accessible to that account.
- Repository paths resolve against the host filesystem.
- Configuration files should be protected using appropriate filesystem permissions.
- Service environment variables must be configured in the service definition or execution environment.

Neither deployment method eliminates the need to protect the Backrest configuration and repository credentials.

## 9\. Configuration Validation Checklist

Before considering a Backrest installation operational, verify the following:

**Instance**

- Instance ID is descriptive and appropriate.
- Authentication is configured appropriately.
- Network access is restricted to intended clients.
- Configuration storage is persistent.

**Repositories**

- Repository locations are correct.
- Repository passwords are securely stored.
- Remote storage credentials are configured.
- Existing repositories have been indexed.
- Repository access has been tested.

**Backup Plans**

- All required source paths are included.
- Exclusion patterns have been reviewed.
- Repository assignments are correct.
- Backup schedules meet recovery requirements.
- Retention policies provide adequate historical coverage.

**Maintenance**

- Prune scheduling is configured.
- Check scheduling is configured.
- Maintenance intervals are appropriate for repository size.

**Recovery**

- A protected copy of `config.json` exists.
- Repository passwords are independently recoverable.
- Storage-provider credentials are recoverable.
- A Backrest recovery procedure has been documented.
- A test restore has been completed.

---

## Additional Resources

- [Backrest Official Documentation](https://garethgeorge.github.io/backrest/)
- [Backrest Getting Started](https://garethgeorge.github.io/backrest/introduction/getting-started)
- [Backrest Operations Guide](https://garethgeorge.github.io/backrest/docs/operations)
- [Backrest Declarative Configuration](https://garethgeorge.github.io/backrest/cookbooks/declarative-config)
- [Restic Documentation](https://restic.readthedocs.io/)

**Remember:** Backrest manages the backup process, but your ability to recover depends on protecting the repositories, credentials, configuration, and recovery procedures that make those backups usable.