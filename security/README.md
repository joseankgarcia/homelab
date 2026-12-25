# Security Overview

Security in the homelab is layered: the network limits who can reach each zone, remote access goes through an encrypted overlay instead of open ports, and inside the Docker VM the stacks are separate Compose projects with their own networks. This page summarizes the controls by layer, then documents the container privileges and secrets handling that need the most care.

*It describes declared configuration and documented design, not verified operation. Implementation status is tracked in the [Hardening Checklist](./security-hardening.md).*

## Controls by Layer

| Layer | Controls | Details |
|---|---|---|
| Network | VLAN segmentation, management isolation, traffic control between zones on the MikroTik gateway | [VLAN Design](../networking/README.md#vlan-design), [Access Control Model](./access-control-model.md) |
| Access | NetBird overlay for remote access, no inbound port forwarding; one outbound Cloudflare Tunnel for n8n | [Traffic Paths](../networking/README.md#traffic-paths) |
| Identity | Key-based SSH administration; Authentik as the identity provider; MFA in progress | [Core Stack](../docker/core) |
| DNS | Pi-hole DNS filtering (primary and backup) | [DNS](../networking/README.md#dns) |
| Containers | Separate Compose projects and networks, declared privileges below | [Stack Overview](../docker/README.md) |
| Secrets | Ignored ```.env``` files with placeholder examples; Vaultwarden as the password manager | [Secrets Handling](#secrets-handling) |
| Visibility | Metrics and logs in Prometheus, Loki and Grafana; no alert rules yet | [Monitoring Stack](../docker/monitoring) |
| Recovery | Restic backup stack; job scripts pending and coverage partial | [Backup & Discovery](../docker/backup-discovery) |

## Container Security Boundaries

| Privilege | Containers | Stack |
|---|---|---|
| Docker socket | Portainer, Homepage, deunhealth | Core, Media |
| Docker socket mounted ```:ro``` (this does not make the Docker API read-only) | Promtail, cAdvisor (via ```/var/run```), Ofelia | Monitoring, Backup & Discovery |
| Host networking | NetBird | Proxy |
| Host PID namespace | Node Exporter | Monitoring |
| Host device ```/dev/net/tun``` | Gluetun | Media |
| Runs as root (```user: "0"```) | Sure ```backup``` (optional profile) | Services |
| Added capabilities | NetBird (```NET_ADMIN```, ```SYS_ADMIN```, ```SYS_RESOURCE```), Pi-hole (```SYS_TIME```), Gluetun (```NET_ADMIN```) | Proxy, Media |
| Host filesystem (read-only) | Node Exporter and cAdvisor (```/```), Promtail (logs), Restic (```/opt/docker```) | Monitoring, Backup & Discovery |
| Shared storage ```/mnt/share``` (read/write) | Homepage, File Browser, Obsidian | Core, Services |
| Shared storage ```/mnt/share``` (read-only) | Restic, Immich (two media folders) | Backup & Discovery, Services |
| Project folder including ```.env``` (read-only) | Sure ```backup``` (optional profile) | Services |
| ```no-new-privileges``` | Nginx Proxy Manager | Proxy |

### Database Ports

| Database | Host port | Network |
|---|---|---|
| Authentik (Core) | ```5433``` | ```proxy``` |
| ```monitoring-db``` (Monitoring) | ```5432``` | ```monitoring``` |
| ```n8n-db``` (Automation) | Not published | ```automation``` |
| Jellystat (Media) | Not published | ```jellyfin``` (external) |
| Immich, Sure (Services) | Not published | Project default, ```sure_net``` |

The two published ports are not bound to a specific host address, so limiting them is up to the firewall.

## Secrets Handling

- **Where they live**: credentials are kept in ```.env``` files, which Git ignores. Projects that need them provide a ```.env.example``` with placeholder values. RSS and Obsidian need none, and Immich's file is optional.
- **Fail fast**: ```${VAR:?message}``` makes Compose stop when a value is missing. It guards the Authentik and Jellystat secrets, Sure's ```SECRET_KEY_BASE```, the Cloudflare Tunnel token and the VPN forwarded port. Compose does not check the other values: it only warns, or passes nothing, and the application may then fail or run without the setting.
- **Default credentials**: the Immich database uses the upstream default password, and Sure falls back to its example database credentials when they are not set.
- **Backups**: the restic source ```/opt/docker``` includes the ```.env``` files, so ```RESTIC_PASSWORD``` protects every other secret once backups run.

**Known limitation:** ```env_file: .env``` passes the whole file to each container that uses it, not only the values it needs. Homepage and Vaultwarden receive the Authentik secret key and database password, n8n and its database receive the tunnel token, and Nginx Proxy Manager and Pi-hole receive the NetBird setup key.

[Back to Homelab](../README.md)
