# Hardware Overview

Hardware specifications and workloads of the homelab's servers and network equipment. Placement in the rack is documented in the [Rack Layout](./rack-layout.md).

*This page describes documented design, not verified operation.*

## Primary Server

| Component | Specification |
|---|---|
| CPU | Intel Xeon E5-2620 v3 |
| Memory | 128GB DDR4 ECC |
| Boot Drive | 1TB Crucial P3 Plus NVMe |
| Storage | 2 x 4TB Western Digital Red Plus (Mirror VDev) |
| Chassis | 4U Rackmount Server |

### Primary Workloads
- Proxmox Hypervisor
- TrueNAS Data Platform
- Zero-Trust Network Access
- Reverse Proxy
- Monitoring & Logging
- Backup DNS
- Media Services
- Automation & Data Processing

## Secondary Server

| Component | Specification |
|---|---|
| Board | OrangePi |
| CPU | H616 64-Bit |
| Memory | 512MB |
| Boot Drive | 16GB MicroSD |
| Storage | Primary Server |

### Primary Workloads
- DNS Server
- Pi-hole DNS Sinkhole
- DNS Dashboard

## Networking Infrastructure

| Role | Device | Notes |
|---|---|---|
| Router | MikroTik hEX S | Gateway routing |
| Switching | NETGEAR 8-Port Gigabit Smart Switch | VLAN-capable segmentation |
| Wireless (WLAN) | TP-Link EAP610 Access Point | Dedicated VLAN for wireless clients |

## Physical Infrastructure
- TRENDnet 24-Port Patch Panel
- CAT-6 RJ-45 Cabling
- Server Rack (enclosed)

## Power Consumption

Values are estimated using hardware TDP and expected utilization.

| Estimate | Power |
|---|---|
| Average | ~150W |
| Peak | ~250W |

[Back to Infrastructure Overview](./README.md)
