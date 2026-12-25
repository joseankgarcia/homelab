# Storage Architecture

The storage architecture separates system disks from data and centralizes the data on TrueNAS. The two 4TB drives are passed from Proxmox to TrueNAS, mirrored, and shared over SMB to the Docker VM, while the system disks of both VMs are allocated from the Proxmox NVMe boot drive. Centralizing the data makes storage mounts and accessibility easier to diagnose, and lets least privilege be applied through TrueNAS ACLs.

*This page describes documented design and declared mounts, not verified operation.*

![Storage Architecture Diagram](../assets/diagrams/Storage-Architecture-Diagram-Homelab.png)

*Editable source: [Storage-Architecture-Diagram-Homelab.drawio](../assets/diagrams/Storage-Architecture-Diagram-Homelab.drawio)*

## Primary Server

### Proxmox (Host)

| Physical drive | Use |
|---|---|
| 1TB Crucial P3 Plus NVMe | Proxmox boot drive; the VM system disks are allocated from it |
| 2 × 4TB Western Digital Red Plus HDD | Passed to TrueNAS |

### TrueNAS VM

| Virtual disk | Size | Notes |
|---|---|---|
| ```Hard Disk (scsi0)``` | 50GB NVMe | Allocated from the Proxmox boot drive |
| ```Hard Disk (virtio1)``` | 4TB HDD | Passed from Proxmox, member of the data vdev |
| ```Hard Disk (virtio2)``` | 4TB HDD | Passed from Proxmox, member of the data vdev |

- **Mount point**: ```/mnt/data```, configured in the TrueNAS SMB shares
- **Data protection**: data vdev configured as a mirror, with scrub tasks enabled

### Docker VM

| Virtual disk | Size | Notes |
|---|---|---|
| ```Hard Disk (scsi0)``` | 200GB NVMe | Allocated from the Proxmox boot drive |

- **Mount point**: ```/mnt/data```, configured in ```/etc/fstab```

## Secondary Server

The OrangePi boots from a 16GB MicroSD card.

## Docker Stack Mounts

Host paths under ```/mnt``` on the Docker VM that the [Docker stacks](../docker/README.md) bind-mount. How these paths map to the ```/mnt/data``` mount above is not documented yet.

| Mount | Used by |
|---|---|
| ```/mnt/share``` | Homepage (Core), File Browser, Obsidian, Immich external libraries (Services), Restic backup source (Backup & Discovery) |
| ```/mnt/pictures``` | Immich upload library (Services) |
| ```/mnt/jellyfin``` | Jellyfin, Sonarr, Radarr, Bazarr media folders (Media) |
| ```/mnt/torrent``` | qBittorrent, NZBGet, Sonarr, Radarr, Lidarr, Bazarr downloads (Media) |
| ```/mnt/pyload``` | pyLoad downloads (Media) |

Only ```/mnt/share``` is a declared backup source ([Backup coverage](../docker/backup-discovery/README.md#backup-coverage)).

[Back to Infrastructure Overview](./README.md)
