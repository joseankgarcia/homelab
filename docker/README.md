# Stack Overview

The containerized services documented here run on the Docker VM (Debian) in eight stacks. A stack is a group of related services with its own folder under ```/opt/docker```; together they hold 12 Docker Compose projects. This page covers how the stacks connect, why they are split this way, the shared conventions and the deployment process. Each stack README covers its own services, storage, settings and web UIs.

*These pages describe declared configuration, not verified operation.*

![Docker Stack Topology](../assets/diagrams/Docker-Stack-Topology-Diagram-Homelab.png)

*Stacks, services, declared Docker networks and ```depends_on``` relationships in the Compose files. Editable source: [Docker-Stack-Topology-Diagram-Homelab.drawio](../assets/diagrams/Docker-Stack-Topology-Diagram-Homelab.drawio)*

## Stacks

| Stack | Responsibility | Services |
|---|---|---|
| [Automation](./automation) | Workflow automation and the Cloudflare Tunnel connector | n8n, PostgreSQL, Cloudflared |
| [Proxy](./proxy) | Ingress, reverse proxying and SSL, backup DNS, overlay remote access | Nginx Proxy Manager, Pi-hole, NetBird |
| [Core](./core) | Foundational services: container management, dashboard, identity, passwords | Portainer, Homepage, Authentik (server, worker, PostgreSQL), Vaultwarden |
| [Services](./services) | General-purpose applications, one Compose project each | File Browser, Immich, Obsidian, Sure |
| [Monitoring](./monitoring) | Metrics, logs, dashboards and alert routing | Prometheus, Grafana, Alertmanager, Node Exporter, cAdvisor, Loki, Promtail, PostgreSQL, pgAdmin |
| [Backup & Discovery](./backup-discovery) | Scheduled backups, pending their job scripts; no discovery service is declared yet | Restic REST Server, Restic, Ofelia, Rclone |
| [RSS](./rss) | RSS feed aggregation | FreshRSS |
| [Media](./media) | Downloads behind a VPN, media management and streaming across the LAN | Gluetun, qBittorrent, NZBGet, Prowlarr, FlareSolverr, nodecast-tv, pyLoad, Sonarr, Radarr, Lidarr, Bazarr, deunhealth, Jellyfin, Jellystat, PostgreSQL |

## Design Decisions

| Decision | Reason |
|---|---|
| One external ```proxy``` network | Nginx Proxy Manager can reach containers in other stacks by name, so Authentik needs no host port |
| NetBird for remote access | Remote access without port forwarding or exposing the network to the public |
| Download clients inside Gluetun's network namespace | Their traffic uses the VPN container's network instead of the regular one ([Media](./media/README.md#-how-it-fits-together)) |
| One Compose project per application in Services | Each application can be deployed, updated and removed independently |
| Data on TrueNAS, apart from system disks | Mounts are easier to diagnose, and access can be limited with ACLs ([Storage](../infrastructure/storage-architecture.md)) |
| Sure on port ```3011``` | Its upstream default, ```3000```, is used by Grafana |

## External Networks

Two networks are declared ```external: true```, so they must exist before the stacks that use them start. ```proxy``` connects the [Proxy](./proxy) and [Core](./core) stacks; ```jellyfin``` is used only by the [Jellyfin project](./media/jellyfin/docker-compose.yml).

```bash
docker network create proxy
docker network create jellyfin
```

Compose creates every other network. The full list is in [Container Networks](../networking/README.md#container-networks).

## Conventions

- **Layout**: six stacks are a single Compose project in the stack folder. Services has four projects, one per application, and Media has two, with [Jellyfin](./media/jellyfin/docker-compose.yml) in its own folder. Projects with settings to fill in have a ```.env.example```.
- **Storage**: application data uses bind mounts relative to the stack folder or named volumes. Shared data uses host paths under ```/mnt``` ([Docker Stack Mounts](../infrastructure/storage-architecture.md#docker-stack-mounts)).
- **Secrets**: real ```.env``` files are ignored by Git ([Secrets Handling](../security/README.md#secrets-handling)).
- **Start order**: services that depend on the Authentik, n8n, Jellystat and Sure databases, Sure's Redis or Gluetun wait for ```service_healthy```, with pyLoad as the exception.
- **Resource limits**: ```cpus``` and ```mem_limit``` are set in the Proxy, Monitoring and RSS stacks.

| Image reference | Used by |
|---|---|
| Digest (fixed) | Immich database and Valkey |
| Version tag | Authentik ```2026.2.1```, pgAdmin ```9.12.0```, Sure's offsite Rclone ```1.71```, the other PostgreSQL databases |
| Release channel | Portainer ```lts```, Immich ```release```, Sure ```stable``` |
| ```:latest``` or no tag | Everything else |
| Built from source | nodecast-tv, from its upstream ```main``` branch |

## Deploying a Stack

You need Docker Engine with the Compose plugin on the Docker VM, a user allowed to run Docker, the external networks above, and the ```/mnt``` paths the stack uses. The steps are the same for every project; the stack READMEs list only the folders, owners and steps that differ.

Replace ```<stack>``` with the project folder, for example ```core``` or ```services/immich```, and ```<service>``` with a service name from the Compose file:

```bash
sudo mkdir -p /opt/docker/<stack> && cd /opt/docker/<stack>
# create the folders listed in the stack README, with their owners
sudo nano docker-compose.yml    # contents of the project's docker-compose.yml
sudo nano .env                  # only if the project uses one; start from its .env.example
docker compose config --quiet   # validate the Compose file and required variables
docker compose up -d
docker compose ps               # check container state and healthchecks
docker compose logs -f <service>
```

Compose has no start dependency between projects, but some setups need another stack: Authentik is reached through Nginx Proxy Manager, and several applications expect HTTPS from it. Starting with [Proxy](./proxy), then [Core](./core), covers both.

In the web UI tables, ```<docker-vm>``` stands for the hostname or IP address of the Docker VM.

### Updating a Stack

```bash
cd /opt/docker/<stack>
docker compose pull             # fetch newer images for the configured tags
docker compose up -d            # recreate the containers whose image or configuration changed
```

nodecast-tv is rebuilt with ```docker compose up -d --build nodecast-tv```.

[Back to Homelab](../README.md)
