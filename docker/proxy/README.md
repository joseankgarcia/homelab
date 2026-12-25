# Self-Hosted Docker Proxy Stack

The Proxy stack is the access layer of the homelab. Nginx Proxy Manager (NPM) routes hostnames to internal services and manages SSL certificates, Pi-hole is the backup DNS server and DNS filter (the primary runs on the OrangePi), and the NetBird client connects the Docker VM to the WireGuard-based overlay used for remote access, without port forwarding or exposing the network to the public.

*This page describes declared configuration, not verified operation.*

## This Stack Contains:

| Service | Image | Ports | Role |
|---|---|---|---|
| [Nginx Proxy Manager](https://github.com/NginxProxyManager/nginx-proxy-manager) | ```jc21/nginx-proxy-manager``` | ```80```, ```443```, ```81``` (admin UI) | Reverse proxy with a web-based UI for proxy hosts and SSL certificates (via Let's Encrypt) |
| [Pi-hole](https://github.com/pi-hole/pi-hole) | ```pihole/pihole``` | ```53``` (TCP/UDP), ```9081``` (HTTP UI), ```4443``` (HTTPS UI) | DNS server with network-wide filtering and local DNS records |
| [NetBird](https://github.com/netbirdio/netbird) | ```netbirdio/netbird``` | host network | WireGuard-based mesh client that creates encrypted peer-to-peer connections; peers are managed in the [NetBird dashboard](https://app.netbird.io/peers) |

### 🔄 How it fits together
![Traffic Flow Diagram](../../assets/diagrams/Traffic-Flow-Diagram-Homelab.png)

*Editable source: [Traffic-Flow-Diagram-Homelab.drawio](../../assets/diagrams/Traffic-Flow-Diagram-Homelab.drawio)*

* A local DNS record in Pi-hole points a hostname at NPM, and an NPM proxy host forwards it to the service. Both are set in the web UIs, so the live records are not in this repository.
* NPM can reach Authentik by container name over the ```proxy``` network. Other services are reached on their published host ports.
* NetBird runs with host networking, so overlay peers connect to the Docker VM itself.

---

## 📦 Setup Instructions

### 🔗 Networks

* NPM and Pi-hole join the external ```proxy``` network, which must already exist: ```docker network create proxy```. The Authentik containers in the [Core Stack](../core) also join it.
* NetBird uses ```network_mode: host```.

### 📁 Volumes

| Service | Host path | Container path |
|---|---|---|
| Nginx Proxy Manager | ```./nginx/data``` | ```/data``` |
| Nginx Proxy Manager | ```./nginx/letsencrypt``` | ```/etc/letsencrypt``` |
| Pi-hole | ```./pihole/etc-pihole``` | ```/etc/pihole``` |
| Pi-hole | ```./pihole/etc-dnsmasq.d``` | ```/etc/dnsmasq.d``` |
| NetBird | ```./netbird/netbird-client``` | ```/etc/netbird``` |

### 🔑 Environment

Start from [.env.example](./.env.example):

| Variable | Used by | Purpose |
|---|---|---|
| ```NPM_DNS``` | Nginx Proxy Manager | DNS server the NPM container resolves with |
| ```FTLCONF_webserver_api_password``` | Pi-hole | Web UI password |
| ```FTLCONF_dns_listeningMode``` | Pi-hole | ```all``` answers queries from any origin (see [Security Notes](#-security-notes)) |
| ```TZ``` | Pi-hole | Time zone |
| ```NB_SETUP_KEY``` | NetBird | Setup key that registers this peer ([how to create one](https://docs.netbird.io/how-to/register-machines-using-setup-keys)) |

### 🚀 Deploy

Follow [Deploying a Stack](../README.md#deploying-a-stack) in ```/opt/docker/proxy``` with these folders:

```bash
sudo mkdir nginx pihole netbird
```

All three services have healthchecks; confirm with ```docker compose ps``` that they become healthy.

---

## ⚙️ Configuration

### Nginx Proxy Manager: Adding Proxy Hosts
Open the admin UI on port ```81```. If it asks for a default login, use ```admin@example.com``` / ```changeme```, and set your own credentials straight away. Then, for each internal service:

1. Go to **Hosts > Proxy Hosts** and choose **Add Proxy Host**.
2. Fill in the domain name, the scheme the service uses (usually ```http```), and where to forward to.
3. Turn on **Websockets Support** if the service needs it, as n8n, Authentik and Obsidian do.
4. For HTTPS, open the **SSL** tab, request or select a certificate and turn on **Force SSL**. Let's Encrypt cannot reach a homelab without forwarded ports, so use **DNS Challenge** with a domain you own.

Example record:
* Domain Name: ```npm.local```
* Forward Hostname / IP: ```192.168.1.10```
* Forward Port: ```81```

For a service on the ```proxy``` network, use its service name instead of the IP address, for example ```authentik-server``` and port ```9000```.

### Pi-hole: Local DNS Records
Log in to the web UI with ```FTLCONF_webserver_api_password``` and go to **Settings > Local DNS Records**. Enter the hostname and the IP address of Nginx Proxy Manager, and add the record.

Example record:
* Domain: ```npm.local```
* IP Address: ```192.168.1.10```

Clients use the primary Pi-hole on the OrangePi, so add the record there as well.

### NetBird
Log in to the [NetBird dashboard](https://app.netbird.io/peers) with the same email as the initial login. The Docker VM appears as a peer once the container registers with ```NB_SETUP_KEY```.

*The proxy host and DNS steps are based on the Craqve/media-stack project, which is no longer online.*

---

## 🌍 Access the Web UIs

| Service | URL |
|---|---|
| Nginx Proxy Manager | ```http://<docker-vm>:81``` |
| Pi-hole | ```http://<docker-vm>:9081/admin``` |
| NetBird | [app.netbird.io](https://app.netbird.io/peers) |

---

## 🔐 Security Notes

*Test changes before implementing in production.*

- **Admin UIs**: keep the NPM admin UI ```:81``` and the Pi-hole UI on trusted networks and block them from WAN traffic.
- **DNS**: never expose ```:53``` to the internet. With ```FTLCONF_dns_listeningMode=all``` Pi-hole answers any origin, so the gateway firewall must keep it off the WAN, or use a more restrictive listening mode.
- **Host firewall**: use host firewall rules to enforce zero-trust access and keep internal Docker networks private.
- **TLS**: enforce strong TLS settings on proxy hosts (disable TLS 1.0/1.1, enable HSTS).
- **Privileges**: NetBird runs with host networking and three added capabilities, and Pi-hole with one ([full list](../../security/README.md#container-security-boundaries)). Grant only what is required, prefer read-only mounts and restrictive volume permissions (600/700), and avoid running containers as root where the image supports a non-root user.
- **NetBird peers**: review the peer list regularly and rotate setup keys.
- **Images**: all three services track ```:latest```. Pin versions in production, patch regularly and follow upstream image advisories.
- **Secrets**: do not commit ```.env``` files, prefer encrypted secrets over plain environment variables, and rotate credentials on a regular basis.
- **Monitoring**: watch logs and DNS traffic for suspicious activity.

---

[Back to Stack Overview](../README.md)
