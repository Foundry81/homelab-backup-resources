# Homelab Backup Resources

Practical resources for planning, implementing, and maintaining backup and recovery strategies in homelab environments.

This repository accompanies a six-part educational series exploring backup infrastructure with [Backrest](https://github.com/garethgeorge/backrest) and [Restic](https://restic.net/), along with the broader practices that make reliable backups and recovery possible.

The goal is to make backup concepts approachable and useful, whether you're protecting a handful of Raspberry Pi systems, a collection of virtual machines, or a more elaborate homelab environment.

## What You'll Find Here

The repository contains practical, adaptable resources developed alongside the series:

- **Planning resources:** Checklists and worksheets for identifying important data, documenting infrastructure, and preparing for recovery.
- **Architecture diagrams:** Visual examples of backup repositories, storage arrangements, and offsite strategies.
- **Backrest resources:** Installation, configuration, and deployment examples.
- **Repository guidance:** Examples covering local storage, network shares, and cloud storage.
- **Recovery resources:** Restic commands, restoration examples, and recovery planning.
- **Automation examples:** Practical approaches to backup notifications and workflow automation.
- **Buddy backups:** Resources for establishing reciprocal offsite backup arrangements.

Resources are intended to be useful independently of the articles. You don't need to follow a particular hardware configuration or adopt every technology shown.

## Repository Structure

```text
homelab-backup-resources/
│
├── README.md
├── LICENSE
│
├── architecture/
│   ├── backup-overview.svg
│   ├── repository-layout.svg
│   └── buddy-backups.svg
│
├── planning/
│   ├── backup-checklist.md
│   ├── architecture-worksheet.md
│   ├── recovery-planning.md
│   └── backup-inventory.md
│
├── backrest/
│   ├── docker/
│   │   └── compose.yaml
│   ├── bare-metal/
│   │   └── installation.md
│   └── configuration/
│
├── repositories/
│   ├── nfs/
│   ├── smb/
│   ├── local-storage/
│   └── cloud-storage/
│
├── recovery/
│   ├── restic-cheatsheet.md
│   ├── restore-examples.md
│   └── recovery-checklist.md
│
├── automation/
│   └── n8n/
│       ├── backup-notifications.json
│       ├── README.md
│       └── examples/
│
└── buddy-backups/
    ├── architecture.svg
    ├── security-checklist.md
    └── configuration.md
```

The repository will develop alongside the six-part series. Some directories and resources will remain empty until their corresponding topics are covered.

## Using These Resources

Everything here is intended to be adapted.

You are welcome to:

- Read and use the Markdown resources directly.
- Fork the repository and maintain your own versions.
- Modify the architecture diagrams to reflect your environment.
- Adapt configuration examples to your own infrastructure.
- Use the checklists and worksheets as starting points for your own documentation.

The examples reflect practical approaches to homelab backup infrastructure. Your hardware, storage arrangements, network, and recovery requirements may be different.

Review configurations and commands before using them in your environment. In particular, make sure you understand the implications of repository replication, storage permissions, encryption, and recovery access.

## Design Principles

A few principles guide the material in this repository:

- **Practicality:** Focus on approaches that can be implemented and maintained.
- **Portability:** Prefer formats and tools that are accessible without specialized software.
- **Adaptability:** Avoid assuming that every homelab looks the same.
- **Recoverability:** Treat successful restoration as the ultimate measure of a backup strategy.
- **Transparency:** Explain the reasoning behind examples and decisions rather than presenting them as universal solutions.

## The Series

This repository accompanies a six-part series covering:

1. Backups in the Homelab
2. Introducing Backrest and Restic
3. Building a Backup Repository
4. Restoring from Backrest and Restic
5. Notifications and Automation
6. Buddy Backups

Resources will be added and updated as the series progresses.

## License

The contents of this repository are made available under the MIT License. See [LICENSE](LICENSE) for details.
