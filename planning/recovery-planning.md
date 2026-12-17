# Homelab Recovery Planning Worksheet

Having a backup is one part of protecting your homelab. Knowing how to recover is another.

A backup may be perfectly healthy, but recovery can still become difficult if you don't know where the data lives, how to access it, or what needs to happen before an application can run again.

Use this worksheet to think through those questions before you need the answers.

## 1\. What Would You Recover First?

Not every system needs to come back online at the same time.

Identify the services and information that would be most important during a recovery.

| System or Service | Business / Personal Importance | Recovery Priority | Reason |
| --- | --- | --- | --- |
|     | High / Medium / Low |     |     |
|     | High / Medium / Low |     |     |
|     | High / Medium / Low |     |     |
|     | High / Medium / Low |     |     |

Consider:

- Services that other systems depend on
- Applications containing important personal information
- Network and infrastructure services
- Systems that would be difficult to rebuild
- Services that can temporarily remain offline

## 2\. What Does Recovery Depend On?

Some systems depend on other infrastructure being available first.

For each important workload, identify what it needs to operate.

| System / Service | Dependencies | Where Are They Hosted? | Recovery Considerations |
| --- | --- | --- | --- |
|     |     |     |     |
|     |     |     |     |
|     |     |     |     |

Examples of dependencies include:

- Network connectivity
- DNS
- Authentication services
- Storage
- Databases
- Container runtimes
- Virtualization platforms
- Configuration files
- Encryption keys and credentials

Think about whether a dependency could become unavailable during the same incident.

## 3\. Can You Access Your Backups?

Consider what happens if the original host or the primary management system is unavailable.

- I know where my backup repositories are located.
- I know how to access them independently of the original host.
- I have the necessary credentials.
- I know where encryption passwords or keys are stored.
- I understand how to access remote or offsite storage.
- I know which software or tools are required to perform a restore.
- I have considered what happens if my normal network or authentication services are unavailable.

**Important access information:**

**Credential or key storage location:**

**Additional tools required:**

## 4\. Where Could You Restore?

A recovery destination does not always need to be the original system.

Consider the alternatives available to you.

| Recovery Destination | Available? | Suitable For | Limitations |
| --- | --- | --- | --- |
| Original system |     |     |     |
| Replacement hardware |     |     |     |
| Another existing host |     |     |     |
| Temporary system |     |     |     |
| Virtual machine |     |     |     |

Think about whether you could restore an individual file, application, or entire workload somewhere else.

## 5\. What Would a Recovery Look Like?

Choose one important system and walk through a hypothetical recovery.

**System or workload:**

**What failed?**

**What information needs to be recovered?**

**Where is the latest usable backup?**

**What is required to access it?**

**Where would you restore the information?**

**What services or dependencies must be available first?**

**How would you confirm the recovery was successful?**

## 6\. Test Your Recovery Process

A small restore test can reveal problems that aren't obvious from a successful backup job.

Record your tests below.

| Test Date | System / Data | Restore Destination | Result | Follow-up Required |
| --- | --- | --- | --- | --- |
|     |     |     |     |     |
|     |     |     |     |     |
|     |     |     |     |     |

Examples of useful tests:

- Restore an individual file.
- Restore an application configuration.
- Restore a Docker volume.
- Recover an application on another host.
- Access a repository without using the original backup host.

## 7\. Recovery Considerations

Think about the following scenarios.

### Original host failure

Could you restore the data to another system?

### Backup destination failure

Do you have another usable copy?

### Accidental deletion

Can you recover a previous version of the information?

### Compromised credentials

Could an attacker access or modify your backup repositories?

### Loss of your primary location

Can you access a separate copy somewhere else?

### Loss of your backup management system

Can you still access the underlying repository and recover your data?

## 8\. Recovery Notes

Use this section to document information that would be useful during an actual recovery.

**Repository locations:**

**Required credentials and keys:**

**Software and tools required:**

**Important configuration files:**

**Recovery documentation location:**

**People who may be able to help:**

**Other considerations:**

## Final Thought

You don't need to test every possible failure scenario.

Start with one important system, perform a small restore, and document what you learned. Each successful test makes the next recovery a little less uncertain.