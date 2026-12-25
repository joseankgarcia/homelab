# Self-Hosted Docker Monitoring Stack

The Monitoring stack collects metrics and logs from the Docker VM and its containers for viewing in Grafana. Prometheus scrapes host, container and service metrics, Promtail ships host and container logs to Loki, and Alertmanager has a starting configuration that still needs the [alerting steps](#alerting) below. The stack also runs a PostgreSQL database with pgAdmin.

*This page describes declared configuration, not verified operation.*

## This Stack Contains:

| Service | Image | Port | Role |
|---|---|---|---|
| [Prometheus](https://github.com/prometheus/prometheus) | ```prom/prometheus``` | ```9090``` | Metrics database; scrapes every ```15s``` and keeps ```15d``` of data |
| [Grafana](https://github.com/grafana/grafana) | ```grafana/grafana-oss``` | ```3000``` | Dashboards for metrics and logs; its data sources are added by hand |
| [Alertmanager](https://github.com/prometheus/alertmanager) | ```prom/alertmanager``` | ```9093``` | Alert routing: ```critical``` alerts to the ```pager``` webhook, everything else to a ```null``` receiver |
| [Node Exporter](https://github.com/prometheus/node_exporter) | ```prom/node-exporter``` | ```9100``` | Host metrics (CPU, memory, disks, filesystems) of the Docker VM |
| [cAdvisor](https://github.com/google/cadvisor) | ```gcr.io/cadvisor/cadvisor``` | ```8080``` | Per-container resource metrics |
| [Loki](https://github.com/grafana/loki) | ```grafana/loki``` | ```3100``` | Log database on the local filesystem |
| [Promtail](https://grafana.com/docs/loki/latest/send-data/promtail/) | ```grafana/promtail``` | Not published | Ships host logs (```/var/log/*log```, ```/var/log/messages```) and Docker container logs to Loki |
| [PostgreSQL](https://www.postgresql.org/) (```monitoring-db```) | ```postgres:15.2``` | ```5432``` | General database managed through pgAdmin; no service in this stack is configured to use it |
| [pgAdmin](https://github.com/pgadmin-org/pgadmin4) | ```dpage/pgadmin4:9.12.0``` | ```8888``` | Web-based UI for managing the database |

### 🔄 How it fits together
![Monitoring Architecture Diagram](../../assets/diagrams/Monitoring-Architecture-Diagram-Homelab.png)

*Editable source: [Monitoring-Architecture-Diagram-Homelab.drawio](../../assets/diagrams/Monitoring-Architecture-Diagram-Homelab.drawio)*

* Scrape jobs in [prometheus.yml](prometheus/prometheus.yml): ```prometheus```, ```node-exporter```, ```cadvisor```, ```loki```, ```alertmanager```.
* Prometheus starts after Node Exporter, cAdvisor and Alertmanager; Grafana starts after Prometheus and Loki.
* Promtail adds ```container_name``` and ```compose_service``` labels when Docker includes them in the log attributes, and drops ```/var/log/fontconfig.log```.

---

## 📦 Setup Instructions

### 🔗 Networks

* All services are on the ```monitoring``` bridge network, created by the Compose file, and reach each other by name (for example ```http://loki:3100```).
* Node Exporter uses the host PID namespace to read host metrics.

### 📁 Volumes and Configuration

The configuration files in this folder are mounted into the containers:

| Service | Host path | Container path |
|---|---|---|
| Prometheus | ```./prometheus``` ([prometheus.yml](prometheus/prometheus.yml)) | ```/etc/prometheus``` (read-only) |
| Prometheus | named volume ```prometheus-data``` | ```/prometheus``` |
| Grafana | named volume ```grafana-data``` | ```/var/lib/grafana``` |
| Grafana | ```./grafana/grafana-data/provisioning``` | ```/etc/grafana/provisioning``` (read-only) |
| Alertmanager | ```./alertmanager``` ([alertmanager.yml](alertmanager/alertmanager.yml)) | ```/etc/alertmanager``` |
| Alertmanager | ```./alertmanager/data``` | ```/alertmanager_data``` |
| Loki | ```./loki/config.yaml``` ([config.yaml](loki/config.yaml)) | ```/etc/loki/config.yaml``` (read-only) |
| Loki | ```./loki/data``` | ```/loki``` |
| Promtail | ```./promtail/config.yaml``` ([config.yaml](promtail/config.yaml)) | ```/etc/promtail/config.yaml``` (read-only) |
| PostgreSQL | ```./postgres/data``` | ```/var/lib/postgresql/data``` |
| pgAdmin | ```./pgadmin/data``` | ```/var/lib/pgadmin``` |

Node Exporter, cAdvisor and Promtail mount host paths (```/proc```, ```/sys```, ```/```, ```/var/log```, ```/var/lib/docker```) read-only. Promtail also mounts ```/var/run/docker.sock```.

### 🔑 Environment

Start from [.env.example](./.env.example):

| Variable | Purpose |
|---|---|
| ```GF_SECURITY_ADMIN_USER```, ```GF_SECURITY_ADMIN_PASSWORD``` | Grafana admin login |
| ```GF_USERS_ALLOW_SIGN_UP=false``` | Disables Grafana self sign-up |
| ```POSTGRES_USER```, ```POSTGRES_PASSWORD```, ```POSTGRES_DB``` | Initialize the database |
| ```PGADMIN_DEFAULT_EMAIL```, ```PGADMIN_DEFAULT_PASSWORD``` | pgAdmin login |
| ```PGADMIN_LISTEN_PORT=80``` | Port inside the container; it must match the ```8888:80``` mapping |
| ```PGADMIN_DISABLE_POSTFIX=1``` | Turns off pgAdmin's internal mail server |
| ```TZ``` | Time zone |

### 🚀 Deploy

Follow [Deploying a Stack](../README.md#deploying-a-stack) in ```/opt/docker/monitoring``` with these folders:

```bash
sudo mkdir -p prometheus alertmanager/data loki/data promtail grafana/grafana-data/provisioning postgres pgadmin/data
sudo chown 65534:65534 alertmanager/data    # Alertmanager runs as nobody
sudo chown 10001:10001 loki/data            # Loki
sudo chown 5050:0 pgadmin/data              # pgAdmin
# copy the configuration files from this folder into the matching subfolders
```

Without these owners, the three containers cannot write their data. The configuration files must stay readable for other users (mode ```644```).

---

## ⚙️ Configuration

### Grafana: Data Sources
The Grafana provisioning folder is mounted, but no provisioning files are included. In the web UI, add Prometheus (```http://prometheus:9090```) and Loki (```http://loki:3100```) as data sources, then build or import dashboards.

### Alerting
Prometheus sends no alerts yet. Three things are needed before one can reach you:

1. Alert rules, loaded through ```rule_files``` in [prometheus.yml](prometheus/prometheus.yml).
2. An ```alerting``` section in the same file that points at ```alertmanager:9093```.
3. A real webhook address for the ```pager``` receiver in [alertmanager.yml](alertmanager/alertmanager.yml), in place of ```webhook.domain.com```.

---

## 🌍 Access the Web UIs

| Service | URL |
|---|---|
| Grafana | ```http://<docker-vm>:3000``` |
| Prometheus | ```http://<docker-vm>:9090``` |
| Alertmanager | ```http://<docker-vm>:9093``` |
| pgAdmin | ```http://<docker-vm>:8888``` |
| cAdvisor | ```http://<docker-vm>:8080``` |
| Loki (API) | ```http://<docker-vm>:3100``` |
| Node Exporter (metrics) | ```http://<docker-vm>:9100/metrics``` |

---

## 🔧 Operational Notes

- **Log retention**: [config.yaml](loki/config.yaml) sets ```retention_period: 168h```, but the compactor does not enable retention, so old logs are not deleted automatically.
- **Promtail state**: its read positions are kept in ```/tmp``` inside the container, so they are lost when the container is recreated.
- **Promtail support**: Grafana ended support for [Promtail](https://grafana.com/docs/loki/latest/send-data/promtail/) on March 2, 2026 and recommends Grafana Alloy. A replacement has not been chosen here.
- **Resource limits**: every service has ```cpus``` and ```mem_limit``` set in the Compose file (Prometheus and Loki have the largest, ```1.00``` CPU with ```2g``` and ```1.5g```).

---

## 🔐 Security Notes

- **Host access**: Node Exporter and cAdvisor mount the whole host filesystem read-only. File permissions still apply: Node Exporter runs as an unprivileged user and cannot read root-only files. Promtail and cAdvisor can also reach the Docker socket; mounting it ```:ro``` does not make the Docker API read-only.
- **Prometheus API**: Prometheus runs with ```--web.enable-lifecycle```, which allows reload and shutdown over HTTP. Keep ```:9090``` private.
- **Loki API**: Loki runs with ```auth_enabled: false```, so anyone who can reach ```:3100``` can read and write logs.
- **Database port**: PostgreSQL (```monitoring-db```) publishes host port ```5432```; it does not need to be reachable outside the host.

---

[Back to Stack Overview](../README.md)
