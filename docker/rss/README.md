# Self-Hosted Docker RSS Stack

The RSS stack runs [FreshRSS](https://github.com/FreshRSS/FreshRSS), a self-hosted RSS feed aggregator with a web-based reader. It is a single container that needs no other service, only internet access to fetch feeds.

*This page describes declared configuration, not verified operation.*

## This Stack Contains:

| Service | Image | Port | Role |
|---|---|---|---|
| [FreshRSS](https://github.com/FreshRSS/FreshRSS) | ```freshrss/freshrss``` | ```8082``` | Feed aggregator, set to refresh at minutes 3 and 33 of every hour (```CRON_MIN: "3,33"```) |

---

## 📦 Setup Instructions

### 📁 Volumes

| Volume | Container path |
|---|---|
| named volume ```freshrss_data``` | ```/var/www/FreshRSS/data``` |
| named volume ```freshrss_extensions``` | ```/var/www/FreshRSS/extensions``` |

Named volumes are outside the declared [backup sources](../backup-discovery/README.md#backup-coverage).

### 🔑 Environment

No ```.env``` file is needed; ```TZ``` and ```CRON_MIN``` are set in the Compose file.

### 🚀 Deploy

Follow [Deploying a Stack](../README.md#deploying-a-stack) in ```/opt/docker/rss```. No extra folders are needed.

---

## 🌍 Access the Web UIs

| Service | URL |
|---|---|
| FreshRSS | ```http://<docker-vm>:8082``` |

Create the admin user on first login.

---

## 🔧 Operational Notes

- The healthcheck runs ```cli/health.php``` every 75 seconds.
- The container is limited to ```0.50``` CPU and ```512m``` memory, and each log file to ```10m```.

---

[Back to Stack Overview](../README.md)
