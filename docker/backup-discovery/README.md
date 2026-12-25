# Self-Hosted Docker Backup & Discovery Stack

The Backup & Discovery stack is set up to back up the Docker stack folders (```/opt/docker```) and the shared storage (```/mnt/share```) into an encrypted restic repository on a REST server. Ofelia schedules the jobs, and Rclone is available to copy the repository to other remotes. No discovery service is declared in this stack yet.

> **Status:** the scheduled jobs call ```backup.sh``` and ```prune.sh```, which are not in this repository. The stack as published here does not take backups until they are added. This page describes declared configuration, not verified operation.

## This Stack Contains:

| Service | Image | Role |
|---|---|---|
| [Restic REST Server](https://github.com/restic/rest-server) (```rest_server```) | ```restic/rest-server``` | Repository server; stores restic repositories in ```./restic/data``` |
| [Restic](https://github.com/restic/restic) | ```restic/restic``` | Backup client; stays idle until a job runs in it |
| [Ofelia](https://github.com/mcuadros/ofelia) | ```mcuadros/ofelia``` | Job scheduler that reads job definitions from Docker container labels |
| [Rclone](https://github.com/rclone/rclone) | ```rclone/rclone``` | Stays idle with read-only access to the restic repository; no copy job is scheduled |

### 🔄 How it fits together
![Backup Flow Diagram](../../assets/diagrams/Backup-Flow-Diagram-Homelab.png)

*Editable source: [Backup-Flow-Diagram-Homelab.drawio](../../assets/diagrams/Backup-Flow-Diagram-Homelab.drawio)*

Jobs defined as labels on the restic container:

| Job | Schedule | Command |
|---|---|---|
| ```backup``` | ```@daily``` | ```/bin/sh /scripts/backup.sh``` |
| ```prune``` | ```@weekly``` | ```/bin/sh /scripts/prune.sh``` |

---

## Backup Coverage

What the restic container can read. The actual backup contents depend on ```backup.sh```:

| Data | Readable | Where it is |
|---|---|---|
| Compose files, ```.env``` files and application data in the stack folders | Yes | ```/opt/docker``` |
| Shared storage, including Immich's external photo and video libraries | Yes | ```/mnt/share``` |
| Databases of Authentik, Sure and Jellystat | No | Named volumes |
| Prometheus, Grafana and FreshRSS data, Sure's uploaded files | No | Named volumes |
| Photos and videos uploaded to Immich | No | ```/mnt/pictures``` |
| File Browser's local folder | No | ```/.data``` |
| Media and downloads | No | ```/mnt/jellyfin```, ```/mnt/torrent```, ```/mnt/pyload``` |

- **Repository inside its own source**: in the documented location, ```./restic/data``` is part of ```/opt/docker```.
- **Same host**: the repository is stored on the Docker VM, next to the data it protects. A copy elsewhere depends on an Rclone remote, which is not configured here.
- **Live databases**: the n8n, Immich and ```monitoring-db``` databases are bind-mounted, so a file-level backup would copy them while they are in use. No database dump step is declared.
- **Sure**: its optional [backup profile](../services/README.md#-sure-backups-optional) writes to its project folder by default, which places those backups inside ```/opt/docker```.

---

## 📦 Setup Instructions

### 🔗 Networks

* All services are on the ```backup``` network, created by the Compose file. No ports are published on the host.

### 📁 Volumes

| Service | Host path | Container path |
|---|---|---|
| REST Server | ```./restic/data``` | ```/data``` |
| Restic | ```/opt/docker``` | ```/backup-src/opt-docker``` (read-only) |
| Restic | ```/mnt/share``` | ```/backup-src/mnt-share``` (read-only) |
| Restic | ```./restic/scripts``` | ```/scripts``` (read-only) |
| Restic | ```./restic/cache``` | ```/root/.cache/restic``` |
| Rclone | ```./rclone/config``` | ```/config/rclone``` |
| Rclone | ```./restic/data``` | ```/restic-repo``` (read-only) |
| Ofelia | ```/var/run/docker.sock``` | ```/var/run/docker.sock``` (read-only) |

### 🔑 Environment

Start from [.env.example](./.env.example):

| Variable | Purpose |
|---|---|
| ```RESTIC_REPOSITORY``` | Restic repository on the REST server (```rest:http://rest_server:8000/lab```) |
| ```RESTIC_PASSWORD``` | Encrypts the repository. Keep a copy outside the homelab; without it the backups cannot be restored |

### 🚀 Deploy

Follow [Deploying a Stack](../README.md#deploying-a-stack) in ```/opt/docker/backup-discovery``` with these folders:

```bash
sudo mkdir -p restic/data restic/scripts restic/cache rclone/config
# add your own backup.sh and prune.sh to ./restic/scripts
```

---

## ⚙️ Configuration

### REST Server Authentication
The Compose file declares no authentication option. The [REST server image](https://github.com/restic/rest-server) turns authentication on by default, so restic needs a user before it can connect. Replace ```<user>``` with a name of your choice; the command asks for the password:

```bash
docker compose exec rest_server create_user <user>
```

Then add ```RESTIC_REST_USERNAME``` and ```RESTIC_REST_PASSWORD``` with those values to ```.env```, leave ```RESTIC_REPOSITORY``` as it is, and run ```docker compose up -d``` again. This login is separate from ```RESTIC_PASSWORD```, which encrypts the repository. Kept out of the address, the password needs no URL encoding; put it in single quotes in ```.env``` if it contains ```$``` or ```#```.

### Initialize the Repository
Create the repository once. This does not back anything up yet:

```bash
docker compose exec restic restic init
```

### First Backup
Once your ```backup.sh``` is in ```./restic/scripts```, run it by hand instead of waiting for the schedule, then list the snapshot and check the repository:

```bash
docker compose exec restic /bin/sh /scripts/backup.sh
docker compose exec restic restic snapshots
docker compose exec restic restic check
```

### Test Restore
The source mounts are read-only, so [restore](https://restic.readthedocs.io/en/stable/050_restore.html) into a separate folder:

1. Create an empty folder outside ```/opt/docker``` and ```/mnt/share```, add it to the restic service's volumes (for example ```/srv/restore-test:/restore```), and run ```docker compose up -d```.
2. Run ```docker compose exec restic restic restore latest --target /restore```.
3. Compare the restored files with the originals.

A restore has not been tested in this homelab yet.

---

## 🔐 Security Notes

- **Backup contents**: ```/opt/docker``` includes the ```.env``` files of the other stacks, so ```RESTIC_PASSWORD``` protects all of them.
- **Docker socket**: Ofelia needs the socket to read job labels and run the jobs. Mounting it ```:ro``` does not make the Docker API read-only.
- **Remote credentials**: Rclone remote credentials live in ```./rclone/config``` and are not part of this repository.

---

[Back to Stack Overview](../README.md)
