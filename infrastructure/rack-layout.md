# Rack Overview

The homelab is housed in an enclosed rack. Servers and devices are placed with priority on:
- Heat Management
- Cable Management
- Accessibility for Maintenance
- Separation for Networking and Computing

*This page describes documented design, not verified operation.*

## Diagram

The layout follows a logical top-down design, with patching and switching above the servers, which keeps maintenance and access straightforward. From top to bottom:

| Position | Equipment |
|---|---|
| Top | Patch panel |
| Upper shelf | Switch |
| Shelf below the switch | Router and OrangePi (Secondary Server) |
| Below the shelves | Primary Server (4U chassis) |
| Rack floor | Access point |
| Bottom / Back | Power Distribution Unit |

Rack unit numbers are not documented.

![Rack Layout Diagram](../assets/diagrams/Rack-Layout-Diagram-Homelab.png)

*Editable source: [Rack-Layout-Diagram-Homelab.drawio](../assets/diagrams/Rack-Layout-Diagram-Homelab.drawio)*

Device specifications: [Patch panel](./hardware.md#physical-infrastructure), [router, switch and access point](./hardware.md#networking-infrastructure), [Secondary Server](./hardware.md#secondary-server), [Primary Server](./hardware.md#primary-server).

## Photos
<img src="../assets/rack-front-view.jpg" alt="Enclosed rack" width="400"> <img src="../assets/server-chassis-front.jpg" alt="Rack front with patch panel, switch, router and OrangePi shelf, primary server and access point" width="400">

*Both photos were taken before the 4U chassis was installed and show the previous 3U one.*

[Back to Infrastructure Overview](./README.md)
