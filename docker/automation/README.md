# Self-Hosted Docker Automation Stack

The Automation stack runs n8n for workflow automation and webhooks, next to a PostgreSQL container intended as its database. It also runs the only public entry point documented in this homelab: a Cloudflare Tunnel connector that publishes n8n through an outbound connection, without inbound port forwarding.

*This page describes declared configuration, not verified operation.*

## This Stack Contains:

| Service | Image | Port | Role |
|---|---|---|---|
| [n8n](https://github.com/n8n-io/n8n) (```n8n-server```) | ```n8nio/n8n``` | ```5678``` | Workflow automation platform with a web-based editor for building and running workflows and webhooks |
| [PostgreSQL](https://www.postgresql.org/) (```n8n-db```) | ```postgres:15``` | Not published | Intended database for n8n (see [Database](#database)) |
| [Cloudflared](https://github.com/cloudflare/cloudflared) (```cloudflared-n8n```) | ```cloudflare/cloudflared``` | Not published | [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/) connector |

### 🔄 How it fits together
![Automation Stack Diagram](../../assets/diagrams/Automation-Stack-Diagram-Homelab.png)

*Editable source: [Automation-Stack-Diagram-Homelab.drawio](../../assets/diagrams/Automation-Stack-Diagram-Homelab.drawio)*

* n8n and PostgreSQL share the ```automation``` bridge network, and n8n starts only after the database reports healthy.
* Cloudflared uses the stack's default network, so it cannot resolve ```n8n-server``` by name. The published host port ```5678``` is one origin the tunnel could use, for example ```http://<docker-vm>:5678```.
* The tunnel's public hostnames and origin are managed in Cloudflare, not in this repository.

---

## 📦 Setup Instructions

### 📁 Volumes

| Service | Host path | Container path |
|---|---|---|
| n8n | ```./data``` | ```/home/node/.n8n``` |
| n8n | ```./files``` | ```/files``` |
| PostgreSQL | ```./postgres-data``` | ```/var/lib/postgresql/data``` |

### 🔑 Environment

Start from [.env.example](./.env.example):

| Variable | Purpose |
|---|---|
| ```N8N_HOST```, ```N8N_PROTOCOL```, ```WEBHOOK_URL``` | Public URL n8n uses for its editor and webhooks (the tunnel hostname) |
| ```N8N_PROXY_HOPS=1``` | n8n sits behind one reverse proxy |
| ```N8N_SECURE_COOKIE=true``` | Login cookies are sent only over HTTPS |
| ```GENERIC_TIMEZONE``` | Time zone for scheduled workflows |
| ```POSTGRES_DB```, ```POSTGRES_USER```, ```POSTGRES_PASSWORD``` | Initialize the PostgreSQL container |
| ```CLOUDFLARE_TUNNEL_TOKEN``` | Token of the Cloudflare Tunnel (required) |

To let workflows read and write the ```/files``` mount, add ```N8N_RESTRICT_FILE_ACCESS_TO=/files```; by default n8n [limits file access](https://docs.n8n.io/2-0-breaking-changes/) to its own folder. The values of ```N8N_PORT```, ```N8N_RUNNERS_ENABLED``` and ```NODE_ENV``` can stay as in the example.

### 🚀 Deploy

Follow [Deploying a Stack](../README.md#deploying-a-stack) in ```/opt/docker/automation``` with these folders:

```bash
sudo mkdir data files postgres-data
sudo chown 1000:1000 data files    # n8n runs as user 1000
```

---

## ⚙️ Configuration

### Database
PostgreSQL is the intended database, but the settings that make n8n use it are not active in this repository. Without them, n8n uses its default SQLite database in ```./data```. The example file has a commented ```DB_TYPE``` / ```DB_POSTGRESDB_*``` block, but enabling it is not enough on its own:

* n8n [documents support](https://docs.n8n.io/deploy/host-n8n/configure-n8n/choose-n8ns-database.md) for PostgreSQL 16 to 18, while the Compose file declares ```postgres:15```. Upgrade to 17 or 18, because n8n expects to end support for 16 in February 2027. A newer major version needs a new or migrated data folder, and from 18 on the image [expects the mount](https://hub.docker.com/_/postgres#pgdata) at ```/var/lib/postgresql```.
* On an existing instance, move the data with n8n's [```export:entities``` and ```import:entities```](https://docs.n8n.io/deploy/host-n8n/configure-n8n/use-the-command-line.md#export-entities) commands. Switching the database does not transfer it.

### First Login and Cloudflare Tunnel
Whoever opens a new n8n first creates its owner account, so do that on the LAN before the hostname is public:

1. Create the tunnel in Cloudflare without a public hostname, put its token in ```CLOUDFLARE_TUNNEL_TOKEN```, and deploy the stack.
2. Set up the n8n hostname privately: a [local DNS record](../proxy/README.md#pi-hole-local-dns-records) pointing at Nginx Proxy Manager, and an HTTPS [proxy host](../proxy/README.md#nginx-proxy-manager-adding-proxy-hosts) to ```<docker-vm>```, port ```5678```, with **Websockets Support** on.
3. Open ```https://n8n.domain.com``` from the LAN and create the owner account.
4. In Cloudflare, add the public hostname to the tunnel, for example with ```http://<docker-vm>:5678``` as its origin. To limit who reaches the editor, add a [Cloudflare Access policy](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/) and keep the webhook paths your workflows need reachable.

Use the same hostname in ```N8N_HOST``` and ```WEBHOOK_URL```.

---

## 🌍 Access the Web UIs

| Service | URL |
|---|---|
| n8n | ```https://n8n.domain.com```, through the proxy host on the LAN and the tunnel from outside |

Port ```5678``` serves plain HTTP and is only the origin for both. Logging in there directly does not work while ```N8N_SECURE_COOKIE=true```.

---

## 🔐 Security Notes

- **Public exposure**: the tunnel hostname serves the n8n editor and its login page, not only webhooks. Create the owner account before publishing it, and keep the tunnel limited to n8n.
- **Tunnel token**: it is passed to Cloudflared on its command line (```tunnel run --token```), so anyone who can inspect the container can read it.
- **Images**: n8n and Cloudflared track ```:latest```; pin versions in production.

---

[Back to Stack Overview](../README.md)
