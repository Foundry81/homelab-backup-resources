# Restic Repository Layout Examples

Restic does not require a separate repository for every protected machine. A repository can contain snapshots from multiple backup operations and sources.

The right layout depends on how the environment is administered, who needs access, how retention is managed, and how recovery will work.

The examples below are organizational patterns, not mandatory Restic directory structures.

## 1. One repository

A simple starting point:

```text
/mnt/backups/
└── restic/
```

This can be appropriate for a small environment where one trusted backup process manages the repository.

Advantages:

- Simple to understand.
- Few repository credentials to manage.
- Straightforward to monitor.

Considerations:

- Access is shared across the sources and jobs using that repository.
- Retention and recovery processes need to account for all snapshots in it.
- A single repository does not provide a separate copy or failure domain.

## 2. Separate repositories by workload

```text
/mnt/backups/
├── raspberry-pi/
│   └── restic/
├── docker-hosts/
│   └── restic/
└── workstations/
    └── restic/
```

This can make sense when workloads have different administrators, access requirements, retention policies, or recovery priorities.

Advantages:

- Clear operational boundaries.
- Different credentials and access policies can be used.
- Maintenance and recovery can be scoped by workload.

Considerations:

- More repositories mean more credentials and maintenance.
- Deduplication does not cross repository boundaries.
- The additional separation should solve a real operational or security requirement.

## 3. Separate storage destinations

```text
/backups/
├── primary/
│   └── restic/
└── secondary/
    └── restic/
```

The directory names are illustrative. They might represent different mounted filesystems, separate NAS devices, or other storage destinations.

A second directory on the same physical disk is not an independent copy. A second repository on another device is also not automatically a copy of the first repository: it must receive backup data through a deliberate backup or repository-copy process.

## 4. Management host separate from repository storage

```text
                 Backup sources
                       |
                       v
                +--------------+
                |   Backrest   |
                |  management  |
                +--------------+
                       |
                       v
                  +---------+
                  | Restic  |
                  +---------+
                       |
               Repository access
                       |
             +---------+---------+
             |                   |
             v                   v
       +-------------+     +-------------+
       | Primary NAS |     | Remote store|
       | repository  |     | repository  |
       +-------------+     +-------------+
```

Backrest can manage jobs while repositories reside on separate storage systems. The management service does not have to own the disks or run on the NAS.

The exact way Restic accesses each destination depends on the backend: a mounted filesystem, SFTP, or an object-storage API are different access methods.

## Choosing repository boundaries

Consider separate repositories when there is a meaningful reason:

- Different trust or administrative boundaries.
- Different retention requirements.
- Different encryption credentials.
- Different storage backends.
- Different recovery objectives.
- Independent access controls.

A separate repository is not automatically a backup copy. A separate directory is not automatically a separate repository. A separate device is not automatically an offsite copy.

## Keep the layout understandable

Use names that describe the purpose or workload, document where each repository actually resides, and record which service accounts can access it.

Avoid creating a complicated directory tree before there is a practical need. A layout that is easy to explain and restore from is more valuable than one that merely looks sophisticated.
