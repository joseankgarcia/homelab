# Infrastructure Overview

The homelab runs on two servers in an enclosed rack. The primary server is a bare-metal Proxmox host that runs the storage platform (TrueNAS) and the Docker container host (Debian) as virtual machines. The secondary server is an OrangePi running Armbian, which handles the DNS queries for the homelab. Storage and containers are isolated from each other as VMs but share one physical host; only the primary DNS runs on separate hardware.

*This page describes documented design, not verified operation.*

![Homelab Architecture](../assets/diagrams/Homelab-Architecture-Diagram-Homelab.png)

*Editable source: [Homelab-Architecture-Diagram-Homelab.drawio](../assets/diagrams/Homelab-Architecture-Diagram-Homelab.drawio)*

## Platform

| Host | Role | Platform | Resources |
|---|---|---|---|
| Primary Server | Hypervisor | [Proxmox VE](https://www.proxmox.com/en/proxmox-virtual-environment) on bare metal | Xeon E5-2620 v3, 128GB DDR4 ECC, 1TB NVMe boot drive, 2 × 4TB HDD |
| TrueNAS VM | Storage: mirrored data vdev, SMB shares | [TrueNAS](https://www.truenas.com/) | 50GB system disk, both 4TB HDDs passed through |
| Docker VM | Container host for the [Docker stacks](../docker/README.md) | [Debian](https://www.debian.org/) | 200GB system disk, TrueNAS share mounted at ```/mnt/data``` |
| Secondary Server | DNS (Pi-hole) | [Armbian](https://www.armbian.com/) on an OrangePi | H616, 512MB, 16GB MicroSD |

**Single points of failure:** both VMs and their system disks depend on the one Proxmox host and its NVMe drive. The TrueNAS mirror covers the loss of one data disk, not of the host. The [backup Pi-hole](../networking/README.md#dns) runs on the Docker VM, so it can cover an OrangePi failure but goes down with the Proxmox host. How clients switch to it is not documented yet.

## Documentation

| Document | Covers |
|---|---|
| [Hardware](./hardware.md) | Specifications and workloads of each server, network and physical infrastructure, power estimates |
| [Rack Layout](./rack-layout.md) | Order of the equipment in the rack, diagram and photos |
| [Storage Architecture](./storage-architecture.md) | Disk layout per host, TrueNAS data protection, Docker stack mounts |
| [Networking](../networking/README.md) | Network devices, VLAN design, DNS and traffic paths |

[Back to Homelab](../README.md)
