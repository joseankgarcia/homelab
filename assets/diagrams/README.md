# Diagrams

Architecture diagrams of the homelab, drawn in [draw.io](https://www.drawio.com/). Every diagram has an editable ```.drawio``` source next to its PNG export, and each PNG also embeds a copy of the diagram so it can be opened in draw.io directly. The diagrams describe the documented design and the configuration declared in the Compose files, not verified runtime state.

## Collection

| View | Diagram | Shows | Used in |
|---|---|---|---|
| Overview | Homelab Architecture ([PNG](./Homelab-Architecture-Diagram-Homelab.png), [source](./Homelab-Architecture-Diagram-Homelab.drawio)) | Network devices and VLANs, Proxmox with the TrueNAS and Docker VMs, the eight stacks, the OrangePi DNS server, the NetBird overlay and the outbound Cloudflare Tunnel | [Root README](../../README.md), [Infrastructure](../../infrastructure/README.md) |
| Physical | Rack Layout ([PNG](./Rack-Layout-Diagram-Homelab.png), [source](./Rack-Layout-Diagram-Homelab.drawio)) | Order of the equipment from the patch panel down to the access point, and the zones of the rack. Rack unit numbers are not documented | [Rack Layout](../../infrastructure/rack-layout.md) |
| Storage | Storage Architecture ([PNG](./Storage-Architecture-Diagram-Homelab.png), [source](./Storage-Architecture-Diagram-Homelab.drawio)) | Proxmox disks, TrueNAS mirror and SMB share, Docker VM ```/mnt/data``` mount, the stack bind-mount paths (mapping not documented) | [Storage Architecture](../../infrastructure/storage-architecture.md) |
| Network | Access Model ([PNG](./Access-Model-Diagram-Homelab.png), [source](./Access-Model-Diagram-Homelab.drawio)) | The LAN devices (the access point's VLAN membership is not documented), the four VLAN zones with the access method and users of each, the Docker stacks in the Services VLAN, the shared ```proxy``` network, the NetBird overlay and the outbound Cloudflare Tunnel | [Networking](../../networking/README.md), linked from the [Access Control Model](../../security/access-control-model.md) |
| Network | Traffic Flow ([PNG](./Traffic-Flow-Diagram-Homelab.png), [source](./Traffic-Flow-Diagram-Homelab.drawio)) | Remote administration over NetBird, public n8n through the Cloudflare Tunnel, and internal DNS and web services. Routes that need a proxy host in Nginx Proxy Manager are marked | [Networking](../../networking/README.md), [Proxy Stack](../../docker/proxy/README.md) |
| Containers | Docker Stack Topology ([PNG](./Docker-Stack-Topology-Diagram-Homelab.png), [source](./Docker-Stack-Topology-Diagram-Homelab.drawio)) | Every Compose project, service, declared Docker network and ```depends_on``` relationship (implicit project default networks are not drawn) | [Stack Overview](../../docker/README.md) |
| Containers | Automation Stack ([PNG](./Automation-Stack-Diagram-Homelab.png), [source](./Automation-Stack-Diagram-Homelab.drawio)) | n8n and its intended PostgreSQL database on the ```automation``` network (n8n waits until the database is healthy, but no connection to it is configured), Cloudflared on the default network, and the paths to n8n: public through the tunnel, LAN through Nginx Proxy Manager (needs a proxy host) | [Automation Stack](../../docker/automation/README.md) |
| Containers | Core Stack ([PNG](./Core-Stack-Diagram-Homelab.png), [source](./Core-Stack-Diagram-Homelab.drawio)) | Authentik server, worker and database on the shared ```proxy``` network, Portainer, Homepage and Vaultwarden on the default network, Docker socket and ```/mnt/share``` mounts. The route from Nginx Proxy Manager to Authentik needs a proxy host | [Core Stack](../../docker/core/README.md) |
| Containers | Services Stack ([PNG](./Services-Stack-Diagram-Homelab.png), [source](./Services-Stack-Diagram-Homelab.drawio)) | File Browser, Obsidian, Immich and Sure as separate Compose projects, the shared storage that the first three mount (Immich only two media folders, read-only), and Sure's optional backup services | [Services Stack](../../docker/services/README.md) |
| Containers | Monitoring Architecture ([PNG](./Monitoring-Architecture-Diagram-Homelab.png), [source](./Monitoring-Architecture-Diagram-Homelab.drawio)) | Host mounts, Prometheus scrape targets, log shipping to Loki, Alertmanager routing, and what still needs manual setup: Grafana data sources, the pgAdmin server connection, and alert rules and delivery | [Monitoring Stack](../../docker/monitoring/README.md) |
| Containers | Backup Flow ([PNG](./Backup-Flow-Diagram-Homelab.png), [source](./Backup-Flow-Diagram-Homelab.drawio)) | Declared backup sources and what they leave out, the restic repository, and the scheduled jobs whose scripts are not in this repository | [Backup & Discovery Stack](../../docker/backup-discovery/README.md) |
| Containers | Media Stack ([PNG](./Media-Stack-Diagram-Homelab.png), [source](./Media-Stack-Diagram-Homelab.drawio)) | Gluetun network namespace and the services behind the VPN, the VPN input port for qBittorrent (it needs port forwarding at the VPN provider), the *arr apps, deunhealth, the Jellyfin project and the host paths each service uses | [Media Stack](../../docker/media/README.md) |

## Visual Conventions

All diagrams share one dark design language, sized to be readable at the width of a GitHub page, with the legend below the content:

| Element | Representation |
|---|---|
| Physical server / equipment | Grey outline |
| Virtual machine, Docker stack | Green outline (VMs and stacks as titled containers) |
| Service / container | Green rounded box |
| Client device | White outline |
| Internet, Cloudflare | Filled grey cloud |
| Router / firewall | Orange |
| LAN device, VLAN zone | Blue (zones dashed) |
| Docker network | Yellow dashed container (solid band for external networks in the topology); yellow dashed line between stacks that share one |
| Shared network namespace | Light blue dashed container; light blue arrow for the VPN tunnel and, in the topology, for ```network_mode: service:``` |
| Storage | Purple mirror vdev and the arrow to the share it backs, orange disks (dashed when allocated from the boot drive), teal mount points and host paths |
| LAN / WAN link | White line without an arrow |
| Request / traffic | White solid arrow |
| ```depends_on``` | White dashed arrow |
| Mount | Teal arrow |
| NetBird overlay | Teal dotted line |
| Cloudflare Tunnel | Amber dashed line |
| Secondary path | Grey solid arrow |
| Not configured / needs manual setup / not documented | Grey dashed outline or line, italic label |

Traffic arrows start at the side that opens the connection, ```depends_on``` arrows at the service that waits, and mount arrows at the path or share that is mounted.

Grey dashed elements mark open items, such as configuration that is not in place or relationships that are not documented. They are not confirmed infrastructure.

## Exporting

Export a source to PNG with the draw.io desktop CLI (```xvfb-run``` provides a virtual display on a headless host, ```-e``` embeds the diagram in the PNG, and ```-s 2``` renders at double resolution):
```bash
xvfb-run -a drawio --no-sandbox -x -f png -e -s 2 -b 20 -o Homelab-Architecture-Diagram-Homelab.png Homelab-Architecture-Diagram-Homelab.drawio
```

Diagram files follow the ```<Subject>-Diagram-Homelab.drawio``` / ```.png``` naming convention.

[Back to Assets](../README.md)
