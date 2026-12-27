# 05 Jellyfin container

Media server running as an unprivileged LXC container (CT 101) on Proxmox, placed on the Media VLAN so the rest of the network can only reach it on its web port. It replaced an earlier Jellyfin VM (VM 100, since deleted) so the iGPU can be shared for hardware transcoding without VM passthrough.

## Design

| Item | Value |
|---|---|
| Type | Unprivileged LXC, Debian 13 "trixie" |
| NIC | VLAN tag 35 (Media) on the VLAN-aware bridge, container firewall on |
| Address | DHCP plus a fixed-IP reservation in the gateway, in the Media subnet |
| Install method | Jellyfin's official install script for Debian |
| Shutdown | Shut the container down from the Proxmox UI before shutting down the node |

## Access path

- Admin PC (Trusted) to Media: TCP 8096 only (gateway rule)
- TVs to Media: TCP 8096 only (gateway rule)
- Remote devices reach Jellyfin through the `ts-media` Tailscale container (see [06 Tailscale](06-tailscale.md)), which is allowed to reach TCP 8096 on this container by a per-container Proxmox firewall rule.
- Datacenter firewall is Input DROP; the container firewall only accepts 8096 from the sources above.
- No ports are forwarded on the router.

## Accounts

- The account made by the first-run wizard is the administrator. Its password was rotated and stored in the password manager.
- A separate non-admin user exists for the second household member. Remote connections are allowed, it is hidden from login screens, and live TV and recording management are meant to be off (set by the owner; the individual toggles were not re-checked here).
- Lockout: the setting showed disabled on the admin and the first user. For the admin it stays off by design (see [decisions](decisions.md) D18), because a locked administrator can only be recovered by editing the database. A non-admin user has a limit of 5. The admin account is hidden from login screens, so sign-in is manual.
- Each person who watches gets their own non-admin account, so progress is kept apart. The TV is signed in to those accounts, not the administrator's. Age limits can be set per account.

## Verified

- Web UI loads from the admin PC through the gateway rule.
- Web UI loads from a phone on cellular via the tailnet.
- The second user logged in remotely over the tailnet after her grant for TCP 8096 to the media node was added (it was blocked before).
- The Proxmox rule for `ts-media` was tested: blocked before the rule, open after.

## Not yet done

- Media libraries (waiting on NAS storage pool and media share)
- Hardware transcoding (Quick Sync) and HDR tests: unverified
- Playback test from a TV
- TLS / reverse proxy
- Backups of the container and the Jellyfin config
- TV and wider family access (plan: family installs Tailscale on a TV and accepts a share of `ts-media`; check TV support first)
