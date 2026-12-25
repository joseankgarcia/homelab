# Roadmap

What I plan to build next in this homelab, in order. Each step ends with a test, so "finished" means I have seen it work.

| Step | Status |
|---|---|
| [1. Automated checks](#1-automated-checks) | In progress |
| [2. Backup scripts and a tested restore](#2-backup-scripts-and-a-tested-restore) | Planned |
| [3. Alert rules](#3-alert-rules) | Planned |
| [4. Ansible for the Docker host](#4-ansible-for-the-docker-host) | Planned |
| [5. Automated deployment of one stack](#5-automated-deployment-of-one-stack) | Planned |

## 1. Automated checks

- **Build:** a [GitHub Actions](https://docs.github.com/en/actions) [workflow](./.github/workflows/validate.yml) that lints the YAML, validates every Compose project and scans for secrets on each pull request and each push to ```main```. It has not run on GitHub yet.
- **Why:** mistakes should show up before they reach the Docker host, and a leaked secret is hard to take back.
- **Finished when:** all checks pass on ```main```, and a test branch with a deliberate mistake fails each one.

## 2. Backup scripts and a tested restore

- **Build:** the missing ```backup.sh``` and ```prune.sh``` for the [Backup & Discovery stack](./docker/backup-discovery), with database dumps instead of copies of live database files.
- **Why:** a backup I have never restored is only a guess, and the later steps change the host.
- **Finished when:** a scheduled backup has run, and I have restored one application and its database from it into a separate folder, started it from that copy and written down the steps.

## 3. Alert rules

- **Build:** a few Prometheus rules, such as a scrape target being down or a disk filling up, sent through Alertmanager to a real receiver in the [Monitoring stack](./docker/monitoring/README.md#alerting).
- **Why:** dashboards only help while I am looking at them.
- **Finished when:** stopping Node Exporter sends me a notification, and starting it again sends the resolved message.

## 4. Ansible for the Docker host

- **Build:** an [Ansible](https://docs.ansible.com/) playbook that sets up the Debian Docker VM: packages, Docker, folders with the right owners, networks and mounts.
- **Why:** the containers are defined as code, but the setup of the host under them is not in this repository.
- **Finished when:** the playbook turns a fresh Debian VM into a host that can start a stack, and a second run changes nothing.

## 5. Automated deployment of one stack

- **Build:** a deployment of one low-risk stack that starts after its change is merged and the checks pass, without opening an inbound port.
- **Why:** it replaces copying files and running commands by hand, on a stack where a mistake costs little.
- **Finished when:** a merged change reaches the running stack without manual steps, and I have rolled one back the same way.

## Possible later

[k3s](https://k3s.io/), a lightweight Kubernetes distribution, with private access through [NetBird](https://netbird.io/). I would keep a NetBird client outside the cluster, so I can still get in when the cluster is down.

[Back to Homelab](./README.md)
