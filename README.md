# Ubuntu Home Lab

**Author:** Juan Perdomo  
**Project started:** December 2026

## Overview

This project documents the development of a self-hosted Ubuntu Server environment designed to build practical experience in Linux administration, networking, containerization, infrastructure monitoring, and cybersecurity.

The environment is hosted on VMware Workstation and remotely administered from both Windows and macOS using SSH.

## Home Lab Dashboard

A centralized dashboard providing live DNS statistics, service availability, system resource utilization, and access to administrative tools.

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
| Homepage | Centralized management dashboard |
| UFW | Host firewall |
| LVM | Logical storage management |
| SSH | Secure remote administration |

## Architecture

The home lab uses a bridged virtual network, allowing the Ubuntu VM to operate as an independent device on the local network.

```mermaid
flowchart TD
    A[Internet] --> B[Home Router]
    B --> C[Windows Host - VMware]
    D[MacBook] -->|SSH| E[Ubuntu Server]
    C --> E
    E --> F[Pi-hole DNS]
    E --> G[UFW Firewall]
    E --> H[Docker Engine]
    H --> I[Uptime Kuma]
    H --> J[Portainer]
    H --> K[Homepage]
    K -->|API| F
    K -->|Status data| I
```

## Virtual Machine Specifications

| Resource | Configuration |
|---|---|
| Operating system | Ubuntu Server 24.04 LTS |
| Virtual CPU | 2 vCPUs |
| Memory | 4 GB |
| Virtual disk | 40 GB |
| Root filesystem | 34 GB |
| LVM reserve | 4 GB |
| Network mode | Bridged |

## Infrastructure Monitoring

Uptime Kuma continuously monitors four services:

- Pi-hole DNS resolution
- Pi-hole web interface availability
- SSH connectivity
- Internet reachability

A dedicated status page provides centralized visibility into service availability and historical uptime.

## Security Implementation

- Configured UFW firewall rules for network services.
- Applied subnet-specific DNS access rules for Docker containers.
- Restricted direct Portainer access to the server's loopback interface.
- Established encrypted SSH tunnels for remote Portainer administration.
- Stored the Pi-hole application password separately from application configuration.
- Mounted the credential file as read-only inside the Homepage container.
- Avoided granting Homepage direct access to the Docker socket.

## Troubleshooting Experience

| Incident | Resolution |
|---|---|
| HTTP 403 response | Identified the process listening on port 80 and corrected the monitoring endpoint. |
| DNS query timeout | Isolated the issue to Docker-to-host communication and configured targeted firewall rules. |
| API authentication failure | Tested the Pi-hole API directly, identified an authentication failure, and corrected the application password. |
| Limited filesystem capacity | Inspected LVM allocation and expanded the existing logical volume without increasing virtual disk capacity. |

## Storage Management

Expanded the root filesystem using previously unallocated LVM capacity.

| Metric | Before | After |
|---|---|---|
| Root filesystem capacity | 19 GB | 34 GB |
| Available storage | 7.7 GB | 22 GB |
| Disk utilization | 57% | 33% |

Created a powered-off VM backup before expanding storage and verified that the original and copied folders matched in size and file count.

All three Docker containers restarted successfully after the VM was powered on.

## Skills Demonstrated

- Linux command-line administration
- TCP/IP networking and DNS troubleshooting
- Docker container deployment and networking
- Docker Compose and YAML configuration
- Firewall administration
- API authentication and credential management
- Infrastructure monitoring
- Logical volume expansion
- Virtual machine backup procedures
- Secure remote administration

## Current Limitations

- All services run on a single virtual machine, creating a single point of failure.
- The current backup resides on the same physical drive as the original VM.
- A full backup restoration has not yet been tested.
- Administrative services are intended for private network access.

## Future Projects

- Implement advanced infrastructure monitoring with Grafana.
- Configure centralized logging and SIEM with Wazuh.
- Develop automated backup procedures.
- Practice SQL and database administration.
- Explore infrastructure automation with Ansible.
- Implement secure remote access through a VPN.

---

This is an ongoing hands-on learning project supporting my development in IT infrastructure, networking, and cybersecurity. I use technical documentation and guided AI assistance while personally performing, testing, and troubleshooting the deployments.
