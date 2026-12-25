# Homelab Hardening Checklist

> A checklist of the security controls I use to harden the homelab environment, and their current status.

The statuses are my own assessment. Container settings can be checked in this repository; network, SSH and MFA settings are configured outside it.

## Security Baseline

| Control | Status | Notes |
|---|---|---|
| No Public Ingress | ✅ | No ports are forwarded from the internet. Exception: n8n is published through an outbound Cloudflare Tunnel ([Automation Stack](../docker/automation)) |
| Overlay Remote Access | ✅ | Remote access is handled through NetBird |
| VLAN Segmentation | ✅ | Client, management, and services traffic are separated |
| Management Isolation | ✅ | Router, switch, and DNS admin interfaces are restricted to management access. Container admin UIs are in the Services VLAN |
| Firewall Rule Review | ✅ | Traffic is controlled between network zones |
| DNS Filtering | ✅ | Pi-hole is used for DNS filtering |
| SSH Key Authentication | ✅ | Administrative access uses key-based authentication |
| Container Stack Separation | ✅ | Services are organized into separate Docker stacks |
| Centralized Monitoring | ✅ | Grafana, Prometheus, and Loki provide metrics and log visibility |
| Log Collection | ✅ | Promtail collects host and container logs |
| Configuration Versioning | ✅ | Compose files and documentation are tracked in Git |
| Reverse Proxy Control | 🟡 | Nginx Proxy Manager routes internal hostnames, but most services still publish host ports directly |
| Alerting | 🟡 | Alertmanager is configured with a placeholder webhook; Prometheus alert rules are not configured yet |
| Backup Planning | 🟡 | The restic backup stack is configured; the backup and prune job scripts are not in the repository yet |
| MFA for Admin Tools | 🟡 | Authentik is the identity provider; MFA will be added to admin tools where supported |
| Vulnerability Review | 🟡 | Periodic review process planned for services and containers |

✅ Implemented · 🟡 In Progress

Container-level privileges and known limitations are documented in the [Security Overview](./README.md#container-security-boundaries).

[Back to Security Overview](./README.md)
