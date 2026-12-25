# Networking Overview

The homelab network is segmented by role into VLANs behind a MikroTik gateway. No ports are forwarded from the internet: remote access goes through the [NetBird](https://github.com/netbirdio/netbird) zero-trust mesh network, and n8n is published through an outbound Cloudflare Tunnel. Inside the LAN, Pi-hole provides DNS and Nginx Proxy Manager routes hostnames to services.

*This page describes documented design and the networks declared in the Compose files, not verified operation. VLAN IDs, subnets and firewall rules are not published here.*

![Access Model Diagram](../assets/diagrams/Access-Model-Diagram-Homelab.png)

*Editable source: [Access-Model-Diagram-Homelab.drawio](../assets/diagrams/Access-Model-Diagram-Homelab.drawio)*

## Network Devices

| Role | Device |
|---|---|
| Router / Firewall | MikroTik hEX S: gateway routing and traffic control between network zones |
| Switch | NETGEAR 8-Port Gigabit Smart Switch: VLAN-capable segmentation |
| Wireless | TP-Link EAP610 Access Point: dedicated VLAN for wireless clients. The VLAN of the access point itself is not documented yet |

Full equipment list: [Hardware Overview](../infrastructure/hardware.md#networking-infrastructure).

## VLAN Design

| Zone | Contains |
|---|---|
| Client VLAN | Normal user devices, for example laptops, desktops and phones |
| Management VLAN | Router, switch and DNS admin interfaces, Pi-hole (DNS) |
| Services VLAN | Docker VM and its services, including their admin UIs |
| Wireless VLAN | Wireless clients of the access point |

The device types are examples, not VLAN assignments: a phone on Wi-Fi is a wireless client. Who can reach each zone is defined in the [Access Control Model](../security/access-control-model.md).

## Traffic Paths

![Traffic Flow Diagram](../assets/diagrams/Traffic-Flow-Diagram-Homelab.png)

*Editable source: [Traffic-Flow-Diagram-Homelab.drawio](../assets/diagrams/Traffic-Flow-Diagram-Homelab.drawio)*

| Path | Entry point | Notes |
|---|---|---|
| Remote administration | NetBird client in the [Proxy Stack](../docker/proxy) | WireGuard-based overlay for the Services and Management VLANs. The route from the overlay to the Management VLAN is not documented yet |
| Public n8n | Cloudflared in the [Automation Stack](../docker/automation) | Outbound-only tunnel; public hostnames and the tunnel origin are configured in Cloudflare |
| Internal web services | Nginx Proxy Manager ```:80```/```:443``` in the [Proxy Stack](../docker/proxy) | Each service needs a [proxy host](../docker/proxy/README.md#nginx-proxy-manager-adding-proxy-hosts): Authentik by name over the shared ```proxy``` network, other services on their published host ports. Those ports can also be opened directly |
| Torrent peers | Gluetun in the [Media Stack](../docker/media) | If the VPN provider has assigned a port, it reaches qBittorrent through the VPN tunnel, not through the gateway |

## DNS

- **Primary**: Pi-hole on the secondary server (OrangePi), serving as the DNS server, DNS sinkhole and DNS dashboard for the homelab.
- **Backup**: a Pi-hole container in the [Proxy Stack](../docker/proxy) on the primary server. How clients switch to it is not documented yet.
- **Local records** point hostnames at Nginx Proxy Manager ([example](../docker/proxy/README.md#pi-hole-local-dns-records)).

## Container Networks

| Network | Type | Used by |
|---|---|---|
| ```proxy``` | External, shared by two stacks | Proxy Stack (Nginx Proxy Manager, Pi-hole), Core Stack (Authentik server, worker and database) |
| ```jellyfin``` | External | Media Stack (Jellyfin, Jellystat, Jellystat database) |
| ```monitoring``` | Bridge | Monitoring Stack |
| ```backup``` | Bridge | Backup & Discovery Stack (no published ports) |
| ```automation``` | Bridge | Automation Stack (n8n, PostgreSQL) |
| ```sure_net``` | Bridge | Services Stack (Sure) |
| ```<project>_default``` | Bridge (implicit) | Portainer, Homepage, Vaultwarden, Cloudflared, FreshRSS, File Browser, Immich, Obsidian, Gluetun, Sonarr, Radarr, Lidarr, Bazarr |
| Gluetun | Shared network namespace | Media Stack services behind the VPN (```network_mode: service:gluetun```) |
| Host | Host networking | NetBird |
| None | ```network_mode: none``` | deunhealth (Media Stack) |

[Back to Homelab](../README.md)
