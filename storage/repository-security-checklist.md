# Restic Repository Security Checklist

A backup repository is valuable infrastructure. Protecting it requires more than enabling encryption.

Use this checklist when designing or reviewing repository access. Not every item applies identically to every backend, and checking a box does not by itself establish an immutable or ransomware-resistant backup design.

## Repository credentials

- [ ] Repository passwords are strong, unique, and stored in an approved password manager or secrets-management system.
- [ ] Repository passwords are stored independently of the repository itself.
- [ ] Recovery personnel know how to retrieve the password if the normal management host is unavailable.
- [ ] Repository passwords are not committed to source control, embedded in container images, or placed in scripts.
- [ ] Backend credentials (such as S3 access keys, SMB credentials, or SSH keys) are managed separately from the Restic repository password.
- [ ] Credentials are rotated or revoked when access is no longer required.

## Identity and permissions

- [ ] Repository operations use a dedicated service account where practical.
- [ ] The service account has only the access required for its job.
- [ ] Repository directories are not broadly writable.
- [ ] NAS export and share permissions have been reviewed.
- [ ] UID/GID mapping and ownership are understood for network filesystem mounts.
- [ ] Administrative access to the storage platform is limited to trusted administrators.
- [ ] Access to delete repositories or underlying storage datasets is separately considered.

## Network access

- [ ] Repository services are reachable only from the systems and networks that need them.
- [ ] Unnecessary inbound access to NAS and storage management interfaces is disabled.
- [ ] Administrative interfaces are not exposed directly to the public internet.
- [ ] Remote access uses appropriately protected connections.
- [ ] Firewall rules and network segmentation are reviewed periodically.

## Mount and destination validation

- [ ] Scheduled jobs verify that the expected NFS or SMB filesystem is mounted before writing.
- [ ] A missing network mount causes the job to fail rather than writing into the local mount-point directory.
- [ ] Repository paths are documented and unambiguous.
- [ ] The backup process is tested using its actual service account.
- [ ] Storage capacity and availability are monitored.

## Object storage

- [ ] Each backup client has its own access key where practical.
- [ ] Access keys have only the permissions required by that client.
- [ ] Credentials are stored securely and are not shared unnecessarily.
- [ ] TLS is used where appropriate to protect client connections.
- [ ] Bucket access and administrative access are understood as separate control layers.
- [ ] Object versioning or object lock requirements have been evaluated rather than assumed.
- [ ] Retention and deletion behavior have been tested with the actual backup application.

## Resilience and recovery

- [ ] At least one additional recovery copy is considered where the data's importance warrants it.
- [ ] Additional copies are protected by access controls independent of the primary repository where practical.
- [ ] Storage redundancy is not being mistaken for backup independence.
- [ ] Repository maintenance and integrity checks are planned.
- [ ] A restore has been tested, not merely assumed to work.
- [ ] Recovery instructions and required credentials are available if the Backrest host is lost.

## Understand the limits

Restic repository encryption protects stored data from being read without the required key. It does not stop someone with sufficient access to the backend from deleting, overwriting, or otherwise damaging repository data.

Likewise:

- RAID is not a backup.
- A second directory on the same disk is not an independent copy.
- A second NAS on the same network is not automatically isolated.
- Object storage is not automatically immutable.
- A successful backup job does not prove that a restore will succeed.

Immutability, offline copies, independent credentials, restricted administrative access, and tested recovery procedures are separate design considerations. Choose controls based on the risks and recovery requirements of the environment.
