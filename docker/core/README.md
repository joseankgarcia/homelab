# Self-Hosted Docker Core Stack

The Core stack holds the foundational services the rest of the homelab is managed through: Portainer for container management, Homepage as the service dashboard, Authentik as the identity provider for single sign-on, and Vaultwarden for passwords.

*This page describes declared configuration, not verified operation. Which applications sign in through Authentik is not documented yet.*

## This Stack Contains:

| Service | Image | Port | Role |
|---|---|---|---|
| [Portainer](https://github.com/portainer/portainer) | ```portainer/portainer-ce:lts``` | ```9443```, ```8000``` | Web-based UI for managing Docker containers, stacks, images and volumes |
| [Homepage](https://github.com/gethomepage/homepage) | ```ghcr.io/gethomepage/homepage``` | ```3009``` | Dashboard for the homelab's services |
| [Authentik](https://github.com/goauthentik/authentik) server and worker | ```ghcr.io/goauthentik/server:2026.2.1``` | Not published | Identity provider for single sign-on |
| [PostgreSQL](https://www.postgresql.org/) (```authentik-db```) | ```postgres:16-alpine``` | ```5433``` | Authentik database |
| [Vaultwarden](https://github.com/dani-garcia/vaultwarden) | ```vaultwarden/server``` | ```8084``` | Password manager server compatible with Bitwarden clients |

### 🔄 How it fits together
![Core Stack Diagram](../../assets/diagrams/Core-Stack-Diagram-Homelab.png)

*Editable source: [Core-Stack-Diagram-Homelab.drawio](../../assets/diagrams/Core-Stack-Diagram-Homelab.drawio)*

* Authentik publishes no host port. It joins the shared ```proxy``` network so Nginx Proxy Manager in the [Proxy Stack](../proxy) can reach it by name.
* The Authentik server and worker share the ```authentik-db``` database and start only after it reports healthy.
* Portainer and Homepage talk to the Docker engine through ```/var/run/docker.sock```.

---

## 📦 Setup Instructions

### 🔗 Networks

* Authentik and its database join the external ```proxy``` network, which must already exist (```docker network create proxy```).
* Portainer, Homepage and Vaultwarden use the stack's default network and publish their ports on the host.

### 📁 Volumes

| Service | Host path | Container path |
|---|---|---|
| Portainer | ```./portainer/config``` | ```/data``` |
| Portainer, Homepage | ```/var/run/docker.sock``` | ```/var/run/docker.sock``` |
| Homepage | ```./homepage/config``` | ```/app/config``` |
| Homepage | ```/mnt/share``` | ```/mnt/share``` |
| Authentik server, worker | ```./authentik/data```, ```./authentik/custom-templates``` | ```/data```, ```/templates``` |
| Authentik worker | ```./authentik/certs``` | ```/certs``` |
| PostgreSQL | named volume ```database``` | ```/var/lib/postgresql/data``` |
| Vaultwarden | ```./vaultwarden/data``` | ```/data``` |

### 🔑 Environment

Start from [.env.example](./.env.example):

| Variable | Purpose |
|---|---|
| ```PG_DB```, ```PG_USER```, ```PG_PASS``` | Authentik database name, user and password, shared by the database, server and worker. ```PG_PASS``` is required |
| ```AUTHENTIK_SECRET_KEY``` | Authentik secret key (required) |
| ```AUTHENTIK_HOST``` | URL of Authentik behind the proxy |
| ```AUTHENTIK_LISTEN__TRUSTED_PROXY_CIDRS``` | Proxy address range Authentik trusts for forwarded headers. ```172.16.0.0/12``` is an example; use the subnet of your ```proxy``` network |
| ```AUTHENTIK_IMAGE```, ```AUTHENTIK_TAG``` | Optional image override |
| ```HOMEPAGE_ALLOWED_HOSTS``` | Hostnames and ports Homepage accepts requests for. Include every address you open it with |
| ```HOMEPAGE_VAR_QBIT_USERNAME```, ```HOMEPAGE_VAR_QBIT_PASSWORD```, ```HOMEPAGE_VAR_N8N_HREF``` | qBittorrent login and n8n link, available to the Homepage configuration |

### 🚀 Deploy

Follow [Deploying a Stack](../README.md#deploying-a-stack) in ```/opt/docker/core``` with these folders:

```bash
sudo mkdir -p portainer homepage vaultwarden authentik/data authentik/certs authentik/custom-templates
sudo chown -R 1000:1000 authentik    # Authentik runs as user 1000
```

---

## ⚙️ Configuration

### Authentik: Reaching it through the Proxy
1. In Pi-hole, add a [local DNS record](../proxy/README.md#pi-hole-local-dns-records) for the hostname in ```AUTHENTIK_HOST```, pointing at Nginx Proxy Manager.
2. In Nginx Proxy Manager, add a [proxy host](../proxy/README.md#nginx-proxy-manager-adding-proxy-hosts) that forwards that hostname to ```authentik-server```, port ```9000```, with an SSL certificate and **Websockets Support** on ([requirements](https://docs.goauthentik.io/install-config/reverse-proxy/)).
3. Open ```https://auth.domain.com/if/flow/initial-setup/```, with your own hostname and the trailing slash, and set the password of the default ```akadmin``` user.

### Vaultwarden: HTTPS
The web vault [needs HTTPS](https://github.com/dani-garcia/vaultwarden#usage). Add a DNS record and a proxy host for it in the same way, forwarding to ```<docker-vm>```, port ```8084```.

### Homepage: Widgets and Links
The dashboard's services, widgets and links are defined in ```./homepage/config```, which is not included in this repository. The ```HOMEPAGE_VAR_*``` variables have no effect until that configuration references them.

---

## 🌍 Access the Web UIs

| Service | URL |
|---|---|
| Portainer | ```https://<docker-vm>:9443``` |
| Homepage | ```http://<docker-vm>:3009``` |
| Vaultwarden | ```https://vault.domain.com```, the hostname of its proxy host |
| Authentik | The address set in ```AUTHENTIK_HOST``` |

---

## 🔐 Security Notes

- **Docker socket**: Portainer and Homepage mount ```/var/run/docker.sock```, which grants control of the Docker host. Homepage also has write access to ```/mnt/share```. Restrict both UIs to trusted networks.
- **Database port**: the Authentik database publishes host port ```5433```; Authentik itself does not need it.
- **Vaultwarden**: anyone who can open it can register by default. Once your accounts exist, add ```SIGNUPS_ALLOWED=false``` to ```.env```, run ```docker compose up -d vaultwarden``` to recreate the container, and check that registering a new account is refused. Settings saved in Vaultwarden's admin page override ```.env```.
- **Backups**: ```./vaultwarden/data``` is inside a declared backup source. The Authentik database is in a named volume and is not ([Backup coverage](../backup-discovery/README.md#backup-coverage)).

---

[Back to Stack Overview](../README.md)
