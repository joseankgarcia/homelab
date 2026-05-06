# Homelab (Work In Progress)

This repository contains my personal homelab with parts of the infrastructure layout, Docker services, networking design, security hardening practices, and, of course, experimenting! 
The main goal for the homelab is to have the ability to build, apply, test, and learn all within this self-hosted environment. 

---

## Overview

This homelab is used for:

- Running self-hosted services with Docker
- Testing infrastructure and security concepts
- Practicing network segmentation and firewall controls
- Monitoring uptime, logs, and system health
- Documenting repeatable deployment and hardening processes

---

## Repository Structure

| Folder | Purpose |
|---|---|
| [`assets/`](./assets) | Images, diagrams, screenshots, and visual references |
| [`docker/`](./docker) | Docker Compose files, service notes, and container documentation |
| [`infrastructure/`](./infrastructure) | Physical and virtual infrastructure documentation |
| [`networking/`](./networking) | Network topology, VLANs, firewall rules, and access design |
| [`security/`](./security) | Security hardening, access controls, patching, and monitoring notes |


## Security Approach

The homelab follows a security-first design:

- No direct public ingress to internal services.
- Remote access through private overlay networking.
- Segmented network through VLANS.
- Key-based administrative access.
- Centralized monitoring and logging.
- Regular backup and recovery planning.

---

## Status

This repository is actively maintained as the homelab grows and new services, controls, and documentation are added.

---
