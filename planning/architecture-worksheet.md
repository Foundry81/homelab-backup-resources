# Homelab Backup Architecture Worksheet

Before choosing backup software or purchasing additional storage, take a little time to understand your existing environment.

This worksheet helps you map the systems you operate, identify where important information lives, and document how that information is protected.

You don't need to produce a complicated infrastructure diagram. A simple inventory and a few notes are enough to get started.

## 1\. Your Environment

Start with a high-level description of your homelab.

**Environment name:**

**Date completed:**

**Primary location:**

**Approximate number of systems:**

**Primary infrastructure platforms:**

**Other relevant infrastructure:**

Examples might include NAS devices, virtualization hosts, Docker systems, Raspberry Pis, physical servers, and cloud services.

## 2\. Systems and Workloads

List the systems that contain information you may need to recover.

| System / Host | Role | Platform | Important Data | Backup Required? |
| --- | --- | --- | --- | --- |
|     |     |     |     |     |
|     |     |     |     |     |
|     |     |     |     |     |
|     |     |     |     |     |
|     |     |     |     |     |

Consider both physical systems and virtual workloads.

A single physical host may run several services, each with different backup requirements.

## 3\. Where Does Your Data Live?

Identify the storage locations used by your systems and applications.

| Storage Location | Type | What It Contains | Approximate Capacity | Criticality |
| --- | --- | --- | --- | --- |
|     | Local disk / NAS / VM / Other |     |     |     |
|     | Local disk / NAS / VM / Other |     |     |     |
|     | Local disk / NAS / VM / Other |     |     |     |

Think about:

- Local system storage
- Network shares
- Docker volumes
- Databases
- Virtual machine disks
- Shared application storage
- External or removable storage

## 4\. Existing Backup Destinations

Document where backups are currently stored.

| Backup Destination | Storage Type | Location | Systems Using It | Independent of Source? |
| --- | --- | --- | --- | --- |
|     |     |     |     |     |
|     |     |     |     |     |
|     |     |     |     |     |

Examples include:

- A separate NAS
- An external hard drive
- A second server
- A remote repository
- Cloud storage

Consider whether the destination is genuinely independent of the system being protected.

## 5\. Backup Relationships

For each important system or workload, document its backup path.

| Source System | Data Protected | Backup Destination | Frequency | Retention |
| --- | --- | --- | --- | --- |
|     |     |     |     |     |
|     |     |     |     |     |
|     |     |     |     |     |

If a backup is copied or replicated to another destination, record that relationship too.

**Additional copies or replication paths:**

**Are any destinations shared by multiple systems?**

**Could one failure affect multiple backup destinations?**

## 6\. Location and Independence

Consider the physical and administrative separation of your copies.

| Copy | Physical Location | Separate Device? | Separate Administrative Access? |
| --- | --- | --- | --- |
| Original data |     |     |     |
| Backup copy 1 |     |     |     |
| Backup copy 2 |     |     |     |

A second copy on another device is useful, but physical separation and independent access can provide additional protection.

## 7\. Identify Potential Gaps

Review your completed worksheets.

- Which important systems have no backup?
- Which systems have only one copy of their data?
- Which backup destinations are shared dependencies?
- Which copies are located in the same physical space?
- Which systems have never been restored?
- Which backups depend on credentials or services that may become unavailable during recovery?

**Gaps identified:**

1. 
2. 
3. 
4. 

## 8\. Your Current Architecture

Use the space below to describe how your backup environment works today.

**Primary systems:**

**Primary backup destination:**

**Additional backup destinations:**

**Offsite storage, if applicable:**

**Replication or synchronization arrangements:**

**Important dependencies:**

**Known limitations:**

## 9\. Improvements to Consider

Identify a few practical changes that would improve your backup coverage.

| Improvement | Expected Benefit | Effort | Priority |
| --- | --- | --- | --- |
|     |     |     |     |
|     |     |     |     |
|     |     |     |     |

## Final Thought

Your backup architecture should reflect the systems and information you actually operate.

You don't need to copy an enterprise design or build an elaborate storage environment. Start with what you have, understand its limitations, and improve the areas where a failure would have the greatest impact.