# Access Control Model

How each network zone can be reached and by whom, as designed. The firewall rules behind it are not published here. Zone contents are described in the [VLAN Design](../networking/README.md#vlan-design), and the routes in [Traffic Paths](../networking/README.md#traffic-paths).

| Asset / Zone | Access Method | Allowed Users | Notes |
|---|---|---|---|
| Client VLAN | LAN only | Internal devices | Normal user devices |
| Wireless VLAN | Not documented yet | Not documented yet | Wireless clients of the access point |
| Management VLAN | LAN / NetBird | Admin only | Router, switch, DNS admin |
| Services VLAN | LAN / NetBird | Admin / approved clients | Docker services and their admin UIs |
| Public Internet | No port forwarding at the gateway | n8n visitors, through the tunnel hostname | n8n is published through an outbound Cloudflare Tunnel. If the VPN provider has assigned a port, qBittorrent also accepts peers on it, inside the [Gluetun](../docker/media) tunnel |

The zones are drawn in the [Access Model diagram](../networking/README.md).

[Back to Security Overview](./README.md)
