# Homelab (Work In Progress)

This repository documents the self-hosted platform I use to practice cloud and DevOps engineering: a Proxmox server running TrueNAS storage and a Debian Docker host, a VLAN-segmented MikroTik network, and eight Docker Compose stacks, including identity, reverse proxying, monitoring, backup and automation. The services are defined as code, and the setup and hardening steps are written down so I can repeat them. Next come automated checks, a tested restore and configuration management: see the [Roadmap](./ROADMAP.md).

*The pages here describe declared configuration and documented design, not verified operation. What is still open is listed under [Status](#status).*

![Homelab Architecture](./assets/diagrams/Homelab-Architecture-Diagram-Homelab.png)

*Focused views of access, traffic, storage, containers and the rack: [Diagram index](./assets/diagrams/README.md)*

---

## Architecture

| Layer | Implementation | Documentation |
|---|---|---|
| Physical | 4U rack server (Xeon E5-2620 v3, 128GB DDR4 ECC), OrangePi, MikroTik hEX S, NETGEAR smart switch and TP-Link EAP610 access point in an enclosed rack | [Hardware](./infrastructure/hardware.md), [Rack Layout](./infrastructure/rack-layout.md) |
| Virtualization | [Proxmox VE](https://www.proxmox.com/en/proxmox-virtual-environment) on bare metal, hosting a TrueNAS VM and a [Debian](https://www.debian.org/) Docker VM | [Infrastructure](./infrastructure/README.md) |
| Storage | [TrueNAS](https://www.truenas.com/) mirrored data vdev (2 × 4TB), shared over SMB to the Docker VM | [Storage Architecture](./infrastructure/storage-architecture.md) |
| Network | Client, Management, Services and Wireless VLANs; [Pi-hole](https://pi-hole.net/) DNS on the OrangePi ([Armbian](https://www.armbian.com/)) with a backup container | [Networking](./networking/README.md) |
| Access | [NetBird](https://netbird.io/) overlay for remote access, [Nginx Proxy Manager](https://nginxproxymanager.com/) for internal hostnames, [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/) for n8n | [Traffic Paths](./networking/README.md#traffic-paths) |
| Containers | 8 stacks in 12 [Docker Compose](https://docs.docker.com/compose/) projects on the Docker VM | [Stack Overview](./docker/README.md) |
| Security | Hardening checklist, access control model and container privilege boundaries | [Security](./security/README.md) |

---

## Docker Stacks

| Stack | Purpose |
|---|---|
| [Automation](./docker/automation) | [n8n](https://n8n.io/) workflow automation and its Cloudflare Tunnel connector |
| [Proxy](./docker/proxy) | Reverse proxy and SSL, backup DNS, NetBird overlay client |
| [Core](./docker/core) | Portainer, Homepage dashboard, [Authentik](https://goauthentik.io/) identity provider, [Vaultwarden](https://github.com/dani-garcia/vaultwarden) |
| [Services](./docker/services) | File Browser, Immich, Obsidian and Sure, one Compose project each |
| [Monitoring](./docker/monitoring) | [Prometheus](https://prometheus.io/) metrics, [Loki](https://grafana.com/oss/loki/) logs, [Grafana](https://grafana.com/oss/grafana/) dashboards and [Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/) |
| [Backup & Discovery](./docker/backup-discovery) | [restic](https://restic.net/) and [rclone](https://rclone.org/) backup tooling; the job scripts are pending |
| [RSS](./docker/rss) | FreshRSS feed aggregation |
| [Media](./docker/media) | Downloads behind a VPN, media management and Jellyfin streaming across the LAN |

The [Stack Overview](./docker/README.md) covers how the stacks connect, why they are split this way and how to deploy one.

---

## Security Approach

The homelab follows a private-by-default design:

- **No inbound port forwarding.** Remote access goes through the NetBird overlay. The only public path documented here is n8n, published through an outbound Cloudflare Tunnel.
- **Segmented network.** Client, management, services and wireless traffic are on separate VLANs, and the router, switch and DNS admin interfaces are restricted to management access.
- **Key-based administrative access** and DNS filtering with Pi-hole.
- **Centralized monitoring and logging** with Prometheus, Grafana, Loki and Promtail.
- **Secrets outside Git.** Stacks that need credentials read them from an ignored ```.env``` file, and the repository holds only ```.env.example``` placeholders. The exceptions are listed in [Secrets Handling](./security/README.md#secrets-handling).

Control status: [Hardening Checklist](./security/security-hardening.md) · Container boundaries: [Security Overview](./security/README.md)

---

## Repository Structure

| Folder | Purpose |
|---|---|
| [`assets/`](./assets) | Architecture diagrams (PNG and editable draw.io sources) and rack photos |
| [`docker/`](./docker) | Compose files, configuration and setup notes for each stack |
| [`infrastructure/`](./infrastructure) | Hardware, rack layout, virtualization and storage |
| [`networking/`](./networking) | Network devices, VLAN design, DNS, traffic paths and container networks |
| [`security/`](./security) | Hardening checklist, access control model and container security boundaries |

---

## Status

This repository is actively maintained as the homelab grows and new services, controls, and documentation are added. Open work:

| Area | Current state |
|---|---|
| Backup jobs | Restic, the REST server and the Ofelia schedule are declared; the ```backup.sh``` and ```prune.sh``` job scripts are not in the repository |
| Backup coverage | The declared sources are ```/opt/docker``` and ```/mnt/share```. Named volumes and Immich uploads are [not included](./docker/backup-discovery/README.md#backup-coverage) |
| Alerting | Alertmanager has a route and a placeholder webhook; Prometheus has no alert rules yet |
| n8n database | PostgreSQL is the intended database; the settings that select it are [not configured here](./docker/automation/README.md#database) |
| Reverse proxy coverage | Most services still publish host ports alongside Nginx Proxy Manager |
| MFA for admin tools | In progress |
| Vulnerability review | Periodic review process planned for services and containers |
