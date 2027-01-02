# Segmented Security Homelab

A documented, default-deny homelab built by a security analyst: VLAN segmentation, zone-based firewalling, virtualization, and a deliberately isolated NAS. This repo holds the design, decisions and build log. It contains **no configs, credentials or backups**.

> **Sanitization note:** addresses are shown with an example scheme (`10.0.<vlan>.0/24`). MAC addresses, serials, hostnames, console IDs and public IPs are intentionally omitted.

## Goals

- Segment the network so a compromised device can only reach what it needs.
- Default-deny between zones, with small, named, documented allow rules.
- Remote access **only** through a VPN (Tailscale/WireGuard). No open inbound ports.
- Keep the NAS offline/air-gapped as far as practical: no cloud or remote-access features.
- Share one service (media) with family without exposing anything else.
- Quiet hardware, reasonable budget.

## Architecture

```mermaid
flowchart LR
    ISP[ISP gateway] --> GW[UniFi Cloud Gateway Max<br/>zone-based firewall]
    GW --> SW[UniFi Flex 2.5G 8 PoE]
    SW -->|native Trusted 20| PC[Admin PC]
    SW -->|trunk: Servers 30 native, Media 35 tagged| PVE[Proxmox VE host]
    SW -->|native Servers 30| NAS[NAS<br/>offline by design]
    PVE --> CT1[Jellyfin LXC<br/>VLAN 35]
    PVE --> CT2[Tailscale node<br/>VLAN 35]
    PVE --> VM1[Vaultwarden VM<br/>Servers VLAN]
    PVE --> CT3[DNS server LXC<br/>Servers VLAN]
    PVE --> CT4[Admin forwarder LXC<br/>Servers VLAN]
    PVE --> VM2[Paperless VM<br/>Servers VLAN]
    VM2 -->|SMB| NAS
    PVE --> VM3[Portainer VM<br/>Servers VLAN]
    PVE --> VM4[Uptime Kuma VM<br/>Servers VLAN]
    SW -->|native Printer 46| PR[Printer]
    TS((Tailnet)) -.-> CT2
    TS -.-> VM1
    CT2 --> CT1
    TS -.-> CT4
    CT4 -.->|HTTPS only| GW
```

## Network zones

| Zone | VLAN | Purpose |
|---|---|---|
| Trusted | 20 | Admin PC and personal devices |
| Servers | 30 | Proxmox host, NAS, infrastructure services |
| Media | 35 | Jellyfin and media services |
| Cameras | 40 | IP cameras (no internet) |
| TVs | 45 | Smart TVs |
| Printer | 46 | Printer (no internet) |
| IoT | 47 | Single-purpose Wi-Fi gadgets (kids' audio device, smart calendar) |
| Guest | 50 | Guests, isolated |

Details: [network design](docs/01-network-design.md), [firewall policy](docs/02-firewall-policy.md).

## Status

| Component | Status |
|---|---|
| Gateway, switch, VLANs, zones | Done |
| Firewall allow-rules (admin, NAS UI, Jellyfin, print, DNS, Paperless, Portainer, uptime checks, RTSP) | Done and tightened; camera rules untested |
| Gateway admin page blocked from other zones | Done, one exception for the admin forwarder; tested from Servers |
| NAS blocked from the internet at the firewall | Done and tested |
| Two-factor sign-in on Proxmox and the NAS | Done |
| Printer on its own VLAN, printing from Trusted only | Done |
| Admin pages over the tailnet (owner only) | Proxmox, DNS console and gateway work from a phone; second user refused; NAS left to the PC |
| Proxmox VE | Installed, VLAN-aware bridge enabled, per-container firewall on |
| NAS (first-run setup, reserved IP, HTTPS-only UI rule, reset recovery) | Done; storage pool pending disk |
| Jellyfin LXC on Media VLAN | Done (no libraries yet; waiting on NAS storage); second user can reach it remotely |
| Tailscale remote access (default-deny policy, Jellyfin forwarder, two users with narrow grants) | Done; TV and extra devices pending |
| Password manager (Vaultwarden VM, tailnet-only, 2FA, encrypted backups, restore and reboot tested, SSH off, two users with 2FA) | Done; homelab passwords and the admin token rotated in; install folder and files root-owned |
| DNS server with ad and threat filtering (Technitium) | Running; Servers, Trusted, Media and TVs use it, Guest and IoT set but untested; NAS blocked from its vendor's domains |
| Nightly backups of every container and VM to the NAS | Done; password and document VM restores tested; failure alerts to phone and chat; unencrypted |
| Documents (Paperless-ngx VM, files on the NAS) | Running from the admin PC; reboot tested; test documents only until there is a second copy and encryption |
| Container management and uptime checks (Portainer, Uptime Kuma) | Running; six monitors up, alerts to phone and chat |
| Photos, media automation, cameras, host metrics, dashboard | Planned ([roadmap](docs/09-roadmap.md)) |
| ISP gateway passthrough and management renumbering | Last step (outage and lockout risk) |

## Docs

- [01 Network design](docs/01-network-design.md)
- [02 Firewall policy](docs/02-firewall-policy.md)
- [03 Proxmox](docs/03-proxmox.md)
- [04 NAS](docs/04-nas.md)
- [05 Jellyfin container](docs/05-jellyfin-lxc.md)
- [06 Tailscale](docs/06-tailscale.md)
- [07 Vaultwarden](docs/07-vaultwarden.md)
- [08 DNS](docs/08-dns.md)
- [09 Roadmap](docs/09-roadmap.md)
- [10 Documents](docs/10-paperless.md)
- [11 Monitoring](docs/11-monitoring.md)
- [Decisions](docs/decisions.md)
- [Build log: mistakes and fixes](docs/build-log.md)
