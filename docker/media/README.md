# Self-Hosted Docker Media Stack

The Media stack handles media storage, organization and viewing across the LAN. Download clients and the indexer manager run behind a Gluetun VPN container, Sonarr and Radarr organize TV shows and movies into the shared media folders (Lidarr manages music downloads, Bazarr subtitles), and Jellyfin streams them. Jellyfin and Jellystat are a [separate Compose project](./jellyfin/docker-compose.yml).

*This page describes declared configuration, not verified operation. The Compose file is based on the [TechHutTV homelab media stack](https://github.com/TechHutTV/homelab/tree/main/media).*

## This Stack Contains:

| Service | Image | Network | Port | Role |
|---|---|---|---|---|
| [Gluetun](https://github.com/qdm12/gluetun) | ```qmcgaw/gluetun``` | stack default | ```FIREWALL_VPN_INPUT_PORTS``` and a fixed ```6881``` (TCP/UDP), plus the ports of the services behind it | VPN client container |
| [qBittorrent](https://github.com/qbittorrent/qBittorrent) | ```linuxserver/qbittorrent``` | Gluetun | ```8081``` (web UI), ```FIREWALL_VPN_INPUT_PORTS``` (torrent listener) | BitTorrent client with a web-based UI |
| [NZBGet](https://github.com/nzbgetcom/nzbget) | ```linuxserver/nzbget``` | Gluetun | ```6789``` | Usenet downloader |
| [Prowlarr](https://github.com/Prowlarr/Prowlarr) | ```linuxserver/prowlarr``` | Gluetun | ```9696``` | Indexer manager for Sonarr, Radarr and Lidarr |
| [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) | ```flaresolverr/flaresolverr``` | Gluetun | ```8191``` | Proxy server used by indexers to get past Cloudflare protection |
| [nodecast-tv](https://github.com/technomancer702/nodecast-tv) | built from source | Gluetun | ```3010``` | Web-based IPTV player, built from its Git repository |
| [pyLoad](https://github.com/pyload/pyload) | ```linuxserver/pyload-ng``` | Gluetun | ```8005``` | Download manager |
| [Sonarr](https://github.com/Sonarr/Sonarr), [Radarr](https://github.com/Radarr/Radarr), [Lidarr](https://github.com/Lidarr/Lidarr) | ```linuxserver/sonarr```, ```linuxserver/radarr```, ```linuxserver/lidarr``` | stack default | ```8989```, ```7878```, ```8686``` | Manage TV shows, movies and music |
| [Bazarr](https://github.com/morpheus65535/bazarr) | ```linuxserver/bazarr``` | stack default | ```6767``` | Subtitles for Sonarr and Radarr |
| [deunhealth](https://github.com/qdm12/deunhealth) | ```qmcgaw/deunhealth``` | none | Not published | Restarts containers labeled for it (qBittorrent) when they become unhealthy |
| [Jellyfin](https://github.com/jellyfin/jellyfin) | ```linuxserver/jellyfin``` | ```jellyfin``` | ```8096```, ```8920``` | Media server |
| [Jellystat](https://github.com/CyferShepard/Jellystat) | ```cyfershepard/jellystat``` | ```jellyfin``` | ```3002``` | Jellyfin statistics |
| [PostgreSQL](https://www.postgresql.org/) (```jellystat-db```) | ```postgres:15.2``` | ```jellyfin``` | Not published | Jellystat database |

### 🔄 How it fits together
![Media Stack Diagram](../../assets/diagrams/Media-Stack-Diagram-Homelab.png)

*Editable source: [Media-Stack-Diagram-Homelab.drawio](../../assets/diagrams/Media-Stack-Diagram-Homelab.drawio)*

* Services with ```network_mode: service:gluetun``` have no network of their own: they share Gluetun's, and their ports are published on the Gluetun container. Their internet traffic is meant to leave through the VPN; the subnet in ```FIREWALL_OUTBOUND_SUBNETS``` is the exception.
* qBittorrent listens on ```FIREWALL_VPN_INPUT_PORTS```. If the VPN provider has assigned that port, peers can connect through the tunnel without a port forwarded at the gateway. ```6881``` is also published on the host, but qBittorrent does not listen on it unless it is the port you set.
* Five of the six services behind Gluetun wait for it to report healthy; pyLoad does not.
* qBittorrent's healthcheck is a ping to the internet. When it fails, deunhealth restarts the container.

---

## 📦 Setup Instructions

### 🔗 Networks

* The Jellyfin project uses the external ```jellyfin``` network, which must already exist: ```docker network create jellyfin```.

### 📁 Volumes

| Service | Host path | Container path |
|---|---|---|
| Gluetun | ```./gluetun``` | ```/gluetun``` |
| qBittorrent, NZBGet, Prowlarr, Sonarr, Radarr, Lidarr, Bazarr | ```./config/<app>``` | ```/config``` |
| pyLoad | ```./pyload/config``` | ```/config``` |
| nodecast-tv | ```./nodecast-tv/data``` | ```/app/data``` |
| qBittorrent, Sonarr, Radarr, Lidarr, Bazarr | ```/mnt/torrent/downloads``` | ```/downloads``` |
| NZBGet | ```/mnt/torrent``` | ```/downloads``` |
| pyLoad | ```/mnt/pyload``` | ```/downloads``` |
| Sonarr, Bazarr, Jellyfin | ```/mnt/jellyfin/TV Shows``` | ```/tv``` (Jellyfin: ```/tvshows```) |
| Radarr, Bazarr, Jellyfin | ```/mnt/jellyfin/Movies``` | ```/movies``` |
| deunhealth | ```/var/run/docker.sock``` | ```/var/run/docker.sock``` |
| Jellyfin | ```./jellyfin-config``` | ```/config``` |
| Jellystat | named volume ```jellystat-backup-data``` | ```/app/backend/backup-data``` |
| PostgreSQL | named volume ```postgres-data``` | ```/var/lib/postgresql/data``` |

NZBGet, Prowlarr and the *arr apps also mount ```/etc/localtime``` read-only. Lidarr has no music library folder mounted, only downloads.

### 🔑 Environment

Start from [.env.example](./.env.example) and, for the Jellyfin project, [jellyfin/.env.example](./jellyfin/.env.example):

| Variable | Purpose |
|---|---|
| VPN provider settings | Required by Gluetun and specific to your provider. The example has commented AirVPN WireGuard keys; the [Gluetun wiki](https://github.com/qdm12/gluetun-wiki) covers the others |
| ```FIREWALL_VPN_INPUT_PORTS``` | Port assigned to you by the VPN provider ([AirVPN example](https://github.com/qdm12/gluetun-wiki/blob/main/setup/providers/airvpn.md#vpn-port-forwarding)), also set as qBittorrent's listening port (required). Compose maps it on the host too, so use a single port that no other service publishes, including ```6881``` |
| ```FIREWALL_OUTBOUND_SUBNETS``` | LAN subnet the services behind Gluetun may reach outside the tunnel |
| ```PUID```, ```PGID```, ```TZ``` | User, group and time zone for qBittorrent, NZBGet, Prowlarr and the *arr apps. pyLoad and Jellyfin have fixed values in Compose |
| ```OIDC_ISSUER_URL```, ```OIDC_CLIENT_ID```, ```OIDC_CLIENT_SECRET```, ```OIDC_CALLBACK_URL``` | nodecast-tv sign-in through an OIDC provider |
| ```POSTGRES_PASSWORD```, ```JWT_SECRET``` | Jellystat database password and token secret (```jellyfin/.env```, both required) |

The user in ```PUID```/```PGID``` needs write access to the ```/mnt``` folders above, otherwise downloads cannot be saved or moved.

### 🚀 Deploy

The stack is two projects. Follow [Deploying a Stack](../README.md#deploying-a-stack) once in ```/opt/docker/media``` and once in ```/opt/docker/media/jellyfin```. The first needs these folders:

```bash
sudo mkdir gluetun config
```

---

## ⚙️ Configuration

### qBittorrent: First Login
Log in as ```admin``` with the temporary password from ```docker compose logs qbittorrent```, then set your own in the web UI settings.

### Connecting the Apps
The connections are set in each app's web UI. These addresses follow from the networks in the Compose file:

| From | To | Address |
|---|---|---|
| Sonarr, Radarr, Lidarr | qBittorrent | ```gluetun:8081``` |
| Sonarr, Radarr, Lidarr | NZBGet | ```gluetun:6789``` |
| Prowlarr | FlareSolverr | ```http://localhost:8191``` |
| Bazarr | Sonarr, Radarr | ```sonarr:8989```, ```radarr:7878``` |

Prowlarr also has to reach Sonarr, Radarr and Lidarr. That connection leaves Gluetun's network, so it depends on the VPN firewall and is not documented yet.

### Download Paths
qBittorrent and the *arr apps mount the same folder as ```/downloads```, so a finished torrent has the same path in both. NZBGet mounts the parent folder: what it sees as ```/downloads/downloads``` is ```/downloads``` in the *arr apps, and files outside that subfolder are not visible to them. Save NZBGet downloads under ```/downloads/downloads``` and add a remote path mapping in the *arr apps.

---

## 🌍 Access the Web UIs

| Service | URL |
|---|---|
| qBittorrent | ```http://<docker-vm>:8081``` |
| NZBGet | ```http://<docker-vm>:6789``` |
| Prowlarr | ```http://<docker-vm>:9696``` |
| nodecast-tv | ```http://<docker-vm>:3010``` |
| pyLoad | ```http://<docker-vm>:8005``` |
| Sonarr | ```http://<docker-vm>:8989``` |
| Radarr | ```http://<docker-vm>:7878``` |
| Lidarr | ```http://<docker-vm>:8686``` |
| Bazarr | ```http://<docker-vm>:6767``` |
| Jellyfin | ```http://<docker-vm>:8096``` |
| Jellystat | ```http://<docker-vm>:3002``` |

---

## 🔐 Security Notes

- **VPN scope**: only the services in Gluetun's network use the VPN. Sonarr, Radarr, Lidarr, Bazarr and Jellyfin use the regular network.
- **Privileges**: Gluetun requires ```NET_ADMIN``` and ```/dev/net/tun```. deunhealth has the Docker socket but no network.
- **Build source**: nodecast-tv is built from the upstream ```main``` branch; review changes before rebuilding.
- **Images**: most images track ```:latest```; pin versions in production.

---

[Back to Stack Overview](../README.md)
