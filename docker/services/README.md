# Self-Hosted Docker Services Stack

The Services stack holds general-purpose applications that do not fit a specific category. Each application is a separate Compose project in its own folder, so it can be deployed, updated and removed independently.

*This page describes declared configuration, not verified operation.*

## This Stack Contains:

| Application | Compose file | Containers | Port | Role |
|---|---|---|---|---|
| [File Browser](https://github.com/filebrowser/filebrowser) | [filebrowser](./filebrowser/docker-compose.yml) | ```filebrowser``` | ```8083``` | Web-based file manager for browsing, uploading and managing files on the shared storage |
| [Immich](https://github.com/immich-app/immich) | [immich](./immich/docker-compose.yml) | server, machine learning, Valkey (```redis```), PostgreSQL | ```2283``` | Photo and video management, with a machine learning container for search and recognition |
| [Obsidian](https://github.com/linuxserver/docker-obsidian) | [obsidian](./obsidian/docker-compose.yml) | ```obsidian``` | ```3003``` | The Obsidian note-taking app in the browser, with the shared storage available as a vault folder |
| [Sure](https://github.com/we-promise/sure) | [sure](./sure/docker-compose.yml) | web, worker, PostgreSQL, Redis, two optional backup containers | ```3011``` | Personal finance application |

| Application | Images |
|---|---|
| File Browser | ```filebrowser/filebrowser``` |
| Immich | ```ghcr.io/immich-app/immich-server```, ```ghcr.io/immich-app/immich-machine-learning```, ```valkey/valkey:8-bookworm```, ```ghcr.io/immich-app/postgres:14-vectorchord0.4.3-pgvectors0.2.0``` |
| Obsidian | ```linuxserver/obsidian``` |
| Sure | ```ghcr.io/we-promise/sure```, ```postgres:16```, ```redis```, ```rclone/rclone:1.71``` (offsite backup) |

### 🔄 How it fits together
![Services Stack Diagram](../../assets/diagrams/Services-Stack-Diagram-Homelab.png)

*Editable source: [Services-Stack-Diagram-Homelab.drawio](../../assets/diagrams/Services-Stack-Diagram-Homelab.drawio)*

* The projects share no Docker network. What File Browser, Immich and Obsidian have in common is ```/mnt/share```: File Browser and Obsidian can change files there, and Immich reads two media folders as external libraries.
* Immich keeps its own uploads apart, in ```/mnt/pictures```.
* Sure does not use the shared storage. Its data is in named volumes.

---

## 📦 Setup Instructions

### 🔗 Networks

* File Browser, Immich and Obsidian use the default network of their Compose project. Sure uses its own ```sure_net``` bridge network.

### 📁 Volumes

| Application | Host path | Container path |
|---|---|---|
| File Browser | ```./filebrowser-db``` | ```/database``` |
| File Browser | ```/mnt/share``` | ```/srv``` |
| File Browser | ```/.data``` | ```/srv/local``` |
| Immich | ```/mnt/pictures``` | ```/usr/src/app/upload``` (upload library) |
| Immich | folders under ```/mnt/share``` | ```/external/videos```, ```/external/photos``` (read-only external libraries) |
| Immich | ```./postgres``` | ```/var/lib/postgresql/data``` |
| Immich | named volume ```model-cache``` | ```/cache``` |
| Obsidian | ```./obsidian-config``` | ```/config``` |
| Obsidian | ```/mnt/share``` | ```/vault``` |
| Sure | named volumes ```app-storage```, ```postgres-data```, ```redis-data``` | application files, database, Redis |

### 🔑 Environment

| Application | Variable | Purpose |
|---|---|---|
| File Browser ([.env.example](./filebrowser/.env.example)) | ```FB_USERNAME``` | Admin username |
| | ```FB_PASSWORD``` | bcrypt hash of the admin password, wrapped in single quotes |
| Immich ([.env.example](./immich/.env.example), optional) | ```IMMICH_VERSION``` | Image tag for the server and machine learning containers (default ```release```) |
| Sure ([.env.example](./sure/.env.example)) | ```SECRET_KEY_BASE``` | Required; for a new install, generate it with ```openssl rand -hex 64``` |
| | ```PORT``` | Host port of the web UI (default ```3011```) |
| | ```OPENAI_ACCESS_TOKEN``` | Optional, enables the AI features |
| | ```APP_DOMAIN```, ```ALLOWED_HOSTS``` | Optional, not in the example: the hostname Sure is served on, and the hostnames it answers to |

Obsidian needs no ```.env``` file.

> **Sure upgrades:** keep the ```SECRET_KEY_BASE``` an existing install already uses. Data encrypted with keys derived from it becomes unreadable if it changes.

### 🚀 Deploy

Follow [Deploying a Stack](../README.md#deploying-a-stack) once per application, in ```/opt/docker/services/<application>```. File Browser runs as user ```1000``` and needs folders it can write to:

```bash
sudo mkdir filebrowser-db
sudo chown 1000:1000 filebrowser-db
sudo mkdir -p /.data
sudo chown 1000:1000 /.data
```

### 💾 Sure Backups (optional)

Sure's Compose file includes two backup services behind Compose profiles. They do not start with a plain ```docker compose up -d```:

| Profile | What it does |
|---|---|
| ```backup``` | Daily backup at 02:00 UTC (```BACKUP_SCHEDULE```) of the database, uploaded files, ```.env``` and Compose file into ```BACKUP_DIR``` (default ```./backups```). Scheduled backups older than ```BACKUP_KEEP_DAYS``` (default 7) are deleted |
| ```backup-offsite``` | Copies the backup folder hourly to the rclone remote in ```BACKUP_DESTINATION``` |

```bash
docker compose --profile backup up -d backup
docker compose --profile backup-offsite up -d backup-offsite
```

The offsite profile needs ```BACKUP_DESTINATION``` and the credentials of its remote. The example file has commented S3 settings; other providers need their own rclone variables in the Compose file.

---

## 🌍 Access the Web UIs

| Application | URL | First login |
|---|---|---|
| File Browser | ```http://<docker-vm>:8083``` | ```FB_USERNAME``` and the password matching ```FB_PASSWORD``` |
| Immich | ```http://<docker-vm>:2283``` | Create the admin user |
| Obsidian | HTTPS proxy host for ```<docker-vm>:3003``` | None configured |
| Sure | HTTPS proxy host for ```<docker-vm>:3011``` | See the [Sure hosting guide](https://github.com/we-promise/sure/blob/main/docs/hosting/docker.md) |

Obsidian and Sure expect HTTPS but publish only an HTTP port, so add a [proxy host](../proxy/README.md#nginx-proxy-manager-adding-proxy-hosts) with an SSL certificate for each. For Obsidian, also turn on **Websockets Support**, because its session [streams over a WebSocket](https://docs.linuxserver.io/selkies/user-guide/reverse-proxy/). Idle sessions drop with the default timeouts, so paste these into **Custom Nginx Configuration** (the settings icon in the proxy host form):

```nginx
proxy_read_timeout 3600s;
proxy_send_timeout 3600s;
```

Then choose ```/vault```, where the shared storage is mounted, as the vault folder in the app. The Obsidian image [requires HTTPS](https://docs.linuxserver.io/images/docker-obsidian/) for its browser session, and Sure's Compose file sets ```RAILS_FORCE_SSL``` and ```RAILS_ASSUME_SSL```.

---

## 🔐 Security Notes

- **Obsidian has no login**: the image has no authentication by default and the Compose file sets none. Its web session includes a terminal, and the container can write to ```/mnt/share```, so anyone who can open the session through its HTTPS address can change the shared files. Put authentication in front of the proxy host and restrict port ```3003``` to the proxy.
- **Shared storage**: File Browser also has read/write access to ```/mnt/share```. Limit its users and permissions.
- **Database credentials**: the Immich database uses the upstream default password ```postgres```, and Sure falls back to its example database credentials when they are not set in ```.env```. Neither database publishes a host port.
- **Sure backups**: the optional ```backup``` service runs as root and reads the project folder, including ```.env```, so its backups contain secrets.
- **Images**: most images track ```:latest```, ```release``` or ```stable```; pin versions in production.

---

[Back to Stack Overview](../README.md)
