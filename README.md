# Ubuntu Home Lab

**Author:** Juan Perdomo  
**Project started:** December 2026  
**Last updated:** December 22, 2026

## Overview

This project documents the development and administration of a self-hosted Ubuntu Server environment designed to build practical experience in Linux administration, networking, virtualization, containerization, infrastructure monitoring, storage management, and cybersecurity.

The environment is hosted on VMware Workstation and administered remotely from Windows and macOS using SSH. Secure remote access is also provided through Tailscale.

## Home Lab Dashboard

A centralized dashboard providing DNS statistics, service availability, system resource utilization, and access to self-hosted applications and administrative tools.

![Perdomo Home Lab Dashboard](screenshots/homepage-dashboard.webp)

## Technologies

| Technology | Purpose |
|---|---|
| Ubuntu Server 24.04 LTS | Linux server operating system |
| VMware Workstation | Virtualization |
| Docker Engine | Container deployment |
| Docker Compose | Declarative application configuration |
| Portainer CE | Container administration |
| Pi-hole | DNS filtering and monitoring |
| Uptime Kuma | Infrastructure availability monitoring |
| Netdata | Real-time system performance monitoring |
| Homepage | Centralized management dashboard |
| Jellyfin | Self-hosted media streaming |
| Seerr | Media discovery and request management |
| Radarr | Movie library management |
| Sonarr | Television library management |
| Prowlarr | Centralized indexer management |
| qBittorrent | Authorized media downloads |
| Tailscale | Secure remote network access |
| UFW | Host firewall |
| LVM | Logical storage management |
| EXT4 | Linux filesystem management |
| SSH | Secure remote administration |
| GitHub | Infrastructure documentation and version control |

## Architecture

The home lab uses a bridged virtual network, allowing the Ubuntu VM to operate as an independent device on the local network.

Remote access is provided through SSH and Tailscale without requiring public router port forwarding.

```mermaid
flowchart TD
    A[Internet] --> B[Home Router]
    B --> C[Windows Host - VMware]
    C --> E[Ubuntu Server]
    D[Windows and macOS Clients] -->|SSH| E
    R[Remote Devices] -->|Tailscale VPN| E

    E --> F[Pi-hole DNS]
    E --> G[UFW Firewall]
    E --> N[Netdata]
    E --> H[Docker Engine]
    E --> S[Dedicated Media Storage]

    H --> I[Uptime Kuma]
    H --> J[Portainer]
    H --> K[Homepage]
    H --> L[Jellyfin]
    H --> M[Media Automation Stack]

    M --> S
    L -->|Read-only access| S
    K -->|API| F
    K -->|Status data| I
```

## Virtual Machine Specifications

| Resource | Configuration |
|---|---|
| Operating system | Ubuntu Server 24.04 LTS |
| Virtual CPU | 2 vCPUs |
| Memory | 6 GB |
| System virtual disk | 40 GB |
| Root filesystem | 34 GB |
| Dedicated media virtual disk | 60 GB |
| Total virtual disk capacity | 100 GB |
| Media filesystem | EXT4 |
| Network mode | Bridged |
| Host platform | Windows / VMware Workstation |

## Infrastructure Monitoring

### Uptime Kuma

Continuously monitors the availability of four infrastructure services:

- Pi-hole DNS resolution
- Pi-hole web interface
- SSH connectivity
- Internet reachability

A dedicated status page provides centralized visibility into service availability and historical uptime.

### Netdata

Provides real-time visibility into server performance, including:

- CPU utilization
- Memory consumption
- Network activity
- Disk utilization
- System processes and resource consumption

The Netdata dashboard is restricted to the server's loopback interface and accessed securely through SSH port forwarding.

### Homepage

Provides a centralized interface for infrastructure monitoring, application access, DNS statistics, and system resource utilization.

## Media Infrastructure

Deployed a containerized media management environment using Docker Compose.

| Application | Responsibility |
|---|---|
| Seerr | Media discovery and requests |
| Radarr | Movie organization and management |
| Sonarr | Television organization and management |
| Prowlarr | Centralized indexer configuration |
| qBittorrent | Authorized file downloads |
| Jellyfin | Media library and streaming |

### Application Integration

```mermaid
flowchart LR
    A[Seerr] --> B[Radarr]
    A --> C[Sonarr]
    D[Prowlarr] --> B
    D --> C
    B --> E[qBittorrent]
    C --> E
    E --> F[Downloads]
    F --> G[Media Import and Organization]
    G --> H[Media Storage]
    H --> I[Jellyfin]
    I --> J[Streaming Clients]
```

### Implementation and Testing

- Deployed individual application containers using Docker Compose.
- Configured application-to-application connectivity through Docker networking.
- Established API authentication between media management applications.
- Configured dedicated download and media library directories.
- Integrated Jellyfin with Seerr.
- Verified a media request from Seerr reached Radarr.
- Tested authorized downloading using an openly licensed demonstration film.
- Verified media resolution using FFprobe.
- Tested manual media import and successful Jellyfin playback.
- Added all media applications to the Homepage dashboard.

Automatic library updates have been configured, with further end-to-end automation testing planned.

## Secure Remote Access

Implemented Tailscale to provide secure access to the home lab from outside the local network.

- Installed Tailscale on Ubuntu Server.
- Connected a mobile device to the private Tailscale network.
- Configured IPv4 forwarding.
- Advertised and approved a restricted subnet route for the server.
- Verified remote access to the Homepage dashboard.
- Avoided exposing application ports through the home router.

Portainer and Netdata remain restricted to loopback interfaces and are accessed through SSH tunnels.

## Security Implementation

- Configured UFW firewall rules for network services.
- Applied subnet-specific DNS access rules for Docker containers.
- Restricted Portainer and Netdata to loopback interfaces.
- Established encrypted SSH tunnels for administrative access.
- Stored the Pi-hole application password separately from application configuration.
- Mounted the credential file as read-only inside the Homepage container.
- Avoided granting Homepage direct access to the Docker socket.
- Limited media applications to dedicated storage directories.
- Configured Jellyfin with read-only access to its media library.
- Configured authentication for media management applications.
- Restricted remote access through Tailscale subnet routing.
- Applied Ubuntu system and security updates.

## Storage Management

### Phase 1: Logical Volume Expansion

Expanded the root filesystem using previously unallocated LVM capacity.

| Metric | Before | After |
|---|---|---|
| Root filesystem capacity | 19 GB | 34 GB |
| Available storage | 7.7 GB | 22 GB |
| Disk utilization | 57% | 33% |

Created a powered-off VM backup before expanding storage and verified that the original and copied folders matched in size and file count.

### Phase 2: Dedicated Media Storage

Provisioned an additional 60 GB virtual disk to separate application data and media files from the operating system filesystem.

- Created a disk partition and EXT4 filesystem.
- Configured persistent mounting using the filesystem UUID in `/etc/fstab`.
- Established ownership and directory permissions.
- Migrated existing media using rsync.
- Verified migration integrity using recursive directory comparison.
- Updated Docker bind mounts.
- Verified persistent mounting and container operation following a system reboot.

### Storage Directory Structure

```text
/srv/media-data/
├── downloads/
│   ├── movies/
│   └── tv/
└── media/
    ├── movies/
    └── tv/
```

Separating media storage from the operating system reduces the risk of media downloads exhausting the root filesystem.

## Troubleshooting Experience

| Incident | Resolution |
|---|---|
| HTTP 403 response | Identified the process listening on port 80 and corrected the monitoring endpoint. |
| DNS query timeout | Isolated Docker-to-host communication issues and configured targeted firewall rules. |
| Pi-hole API authentication failure | Tested the API directly and corrected application credentials. |
| Limited filesystem capacity | Inspected LVM allocation and expanded the logical volume. |
| SSH authentication failure | Identified the correct Linux user account and successfully established remote access. |
| Docker socket permission denied | Verified Linux group membership and used privileged Docker administration where required. |
| Prowlarr API connection failure | Tested API endpoints from inside a container and corrected an incorrect application integration. |
| Jellyfin HTTP 503 response | Examined container logs and identified an IP-based access restriction affecting Docker-to-host communication. |
| Media import failure | Verified file resolution using FFprobe and successfully completed a manual library import. |
| Tailscale connectivity issue | Inspected subnet routes, IP forwarding, firewall configuration, and application connectivity. |
| Netdata connection refused | Identified an incorrect SSH tunnel origin and established local port forwarding from the client workstation. |

## Skills Demonstrated

### Linux Administration

- Linux command-line administration
- User and group permissions
- Systemd service management
- System patching
- Filesystem and storage management
- Log analysis

### Networking and Security

- TCP/IP networking
- DNS configuration and troubleshooting
- Firewall administration
- SSH tunneling and port forwarding
- VPN configuration
- Subnet routing
- API authentication and credential management
- Network connectivity troubleshooting

### Virtualization and Containerization

- VMware Workstation administration
- Virtual machine resource allocation
- Docker container deployment
- Docker networking
- Docker Compose and YAML configuration
- Persistent storage and bind mounts
- Container health monitoring

### Infrastructure Operations

- Service availability monitoring
- Real-time system performance monitoring
- Backup procedures
- Storage migration and integrity verification
- Technical documentation
- Structured troubleshooting

## Current Limitations

- All services run on a single virtual machine, creating a single point of failure.
- The current backup resides on the same physical drive as the original VM.
- A full backup restoration has not yet been tested.
- Physical host availability is required for the virtual machine to operate.
- Media storage capacity is limited to 60 GB.
- Additional automated media workflow and smart TV testing is planned.

## Future Projects

- [ ] Implement automated backup and restoration procedures.
- [ ] Configure SSH key-based authentication.
- [ ] Implement Tailscale Serve for private administrative application access.
- [ ] Configure Samba file sharing.
- [ ] Implement centralized logging and SIEM with Wazuh.
- [ ] Implement advanced monitoring with Grafana and Prometheus.
- [ ] Practice SQL and database administration.
- [ ] Explore infrastructure automation with Ansible.
- [ ] Build Python scripts for system administration.
- [ ] Explore Active Directory and Windows Server administration.

---

This is an ongoing hands-on learning project supporting my
development in IT infrastructure, networking, and cybersecurity.

I use technical documentation and guided AI assistance while
personally performing, testing, and troubleshooting deployments.
