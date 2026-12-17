# Installing Backrest on Linux

Backrest can run directly on a Linux host without Docker.

This is a useful option for systems where you prefer managing applications through the operating system, or where Docker isn't part of your existing infrastructure.

Backrest is distributed as a standalone executable and includes an installation script that can configure it as a system service.

This guide covers a standard Linux installation using systemd.

## Prerequisites

Before installing Backrest, you'll need:

- A supported Linux system.
- A user account that will run Backrest.
- `curl` and the tools required to extract the release archive.
- Access to the directories you intend to protect.
- Access to your intended backup repository.

Backrest manages its own compatible Restic installation by default, so a separate Restic installation isn't normally required.

## Installation

The official installation script can download the latest Backrest release, install the executable, and configure it as a system service.

For a standard Linux service installation:

```bash
curl -fsSL https://raw.githubusercontent.com/garethgeorge/backrest/main/install.sh | bash
```

The installer normally configures Backrest to run under your current user account.

If you'd prefer to explicitly select system-service installation and avoid the experimental desktop tray option:

```bash
curl -fsSL https://raw.githubusercontent.com/garethgeorge/backrest/main/install.sh | bash -s -- --no-tray
```

The installer requires elevated privileges when installing the binary and configuring the service.

**A note about installation scripts:** This command downloads and executes a script from the project's GitHub repository. If you'd prefer to inspect the script before running it, download it first and review its contents.

## Starting and Checking Backrest

The installer configures Backrest to start automatically.

On a system using systemd, you can inspect its status with:

```bash
systemctl status backrest
```

To start or stop the service manually:

```bash
sudo systemctl start backrest
sudo systemctl stop backrest
```

To inspect service logs:

```bash
journalctl -u backrest
```

Follow the log output in real time:

```bash
journalctl -u backrest -f
```

## Accessing the Web Interface

By default, Backrest listens on:

```bash
http://localhost:9898
```

Open this address from a browser running on the same host.

The default configuration binds to the loopback interface, meaning the web interface is not automatically exposed to other systems on your network.

If you need remote access, configure the listening address deliberately and consider how authentication, firewall rules, and network access will be managed.

The installer supports an option to enable remote access:

```bash
curl -fsSL https://raw.githubusercontent.com/garethgeorge/backrest/main/install.sh | bash -s -- --allow-remote-access
```

This changes the listening address to `0.0.0.0:9898`.

Exposing the service on all interfaces should be accompanied by appropriate access controls. Do not assume that changing the listening address alone provides secure remote access.

## Configuration and Application Data

By default, Backrest stores its configuration and application data in directories associated with the user running the service.

Typical locations are:

```bash
~/.config/backrest/
~/.local/share/backrest/
```

The configuration file is normally:

```bash
~/.config/backrest/config.json
```

The application data directory also contains Backrest-managed data, including its managed Restic installation when applicable.

These locations can be changed using environment variables:

| Variable | Purpose |
| --- | --- |
| `BACKREST_CONFIG` | Location of the Backrest configuration file |
| `BACKREST_DATA` | Application data directory |
| `BACKREST_PORT` | Network address and port used by the web interface |
| `BACKREST_RESTIC_COMMAND` | Optional path to a specific Restic executable |
| `XDG_CACHE_HOME` | Cache directory |

Avoid moving or deleting these directories without understanding their contents. They contain information needed to manage your Backrest installation.

## Filesystem Permissions

One of the advantages of running Backrest directly on Linux is that it can access files through the host filesystem.

However, the account running Backrest must have appropriate permissions.

Consider:

- Whether the service account can read the directories being protected.
- Whether repository directories are accessible.
- Whether restored files can be written to the intended destination.
- Whether network-mounted storage is available when Backrest starts.

Avoid running Backrest as root simply to bypass permission problems. Grant the service account the access it actually needs.

## Initial Setup

Once Backrest is running, open its web interface.

During the initial setup, you'll configure an instance identifier and create authentication credentials.

You'll then be able to add a repository and begin defining backup plans.

See the companion [Backrest configuration reference](https://github.com/Foundry81/homelab-backup-resources/blob/main/backrest/configuration/config-reference.md) for additional information about the configuration elements you'll encounter.

## Further Reading

- [Official Backrest documentation](https://garethgeorge.github.io/backrest/)
- [Backrest GitHub repository](https://github.com/garethgeorge/backrest)
- [Backrest installation script](https://github.com/garethgeorge/backrest/blob/main/install.sh)
- [Backrest getting started guide](https://garethgeorge.github.io/backrest/introduction/getting-started)