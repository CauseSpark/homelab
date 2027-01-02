# 11 Container management and uptime checks

## Goal

See the Docker containers in one place, and get told when a service stops.

## Placement

| Item | Value |
|---|---|
| `portainer-vm` (VM 107) | Debian 13, 2 GB RAM, 20 GB disk; Portainer CE (`lts`), HTTPS on 9443; Edge features off |
| `uptimekuma-vm` (VM 108) | Debian 13, 1 GB RAM, 16 GB disk; Uptime Kuma 2, HTTP on 3001 |
| SSH | Not installed on either; commands run through the guest agent |

## Portainer

- It shows Docker containers only. Hypervisor containers and VMs do not appear.
- The document VM is connected through the Portainer agent (port 9001). The agent has full control of Docker there, so its VM firewall accepts 9001 from the Portainer address only.
- The password manager VM is deliberately not connected.

## Monitors

| Monitor | Type | What it checks |
|---|---|---|
| DNS | DNS | A lookup through the DNS server |
| NAS | TCP port | The NAS web UI port |
| Paperless | HTTP | The web page |
| Portainer | HTTPS | The web page (self-signed certificate, so certificate errors are ignored) |
| Jellyfin | HTTP | The `/health` address |
| Vaultwarden | Push | A heartbeat from the password VM |

Alerts go to phone push (ntfy) and a chat channel. Both test messages arrived. The notification topic, webhook address and push token are secrets and are not recorded here.

## Password VM heartbeat

The password VM accepts no inbound connections, and that stays so. A systemd timer there runs every minute and calls Uptime Kuma only while the container reports healthy. The push address is kept in a root-only file. The monitor expects a heartbeat every 120 seconds.

## Firewall

- Gateway: Trusted to each web UI (one address, one port), and one rule from the Uptime Kuma address to Jellyfin.
- VM and container firewalls: one extra line per checked service, from the Uptime Kuma address to that service's port. The Uptime Kuma VM accepts 3001 from Trusted and from the password VM.

## Verified

- All six monitors showed Up.
- The document VM and its containers are visible in Portainer.

## Limits

- Uptime Kuma runs on the same machine as most of what it watches. If that machine stops, no alert is sent.
- No real outage has been simulated yet; only the notification test buttons.
- No backup of the two new VMs has been checked yet.
- Both web UIs are reachable from the local network only, and Uptime Kuma is plain HTTP.
