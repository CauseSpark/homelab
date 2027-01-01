# 03 Proxmox VE

## Install

- Proxmox VE 9.x on a small-form-factor PC, single NVMe disk, ext4.
- Management address on the Servers VLAN (static), web UI on TCP 8006, reachable only from Trusted.
- Installer written to USB with Rufus in **DD image mode** (copying the ISO onto a stick does not make it bootable).

## Post-install

1. **Repositories:** the enterprise repos need a subscription, so they were disabled and the no-subscription repo enabled. Package refresh then succeeded.
2. **Updates:** full upgrade, including a kernel update and a reboot.
3. **VLAN-aware bridge:** enabled on the main bridge so VMs can be tagged onto other VLANs:

```
iface vmbr0 inet static
    ...
    bridge-vlan-aware yes
    bridge-vids 2-4094
```

## Sign-in

- Two-factor (TOTP) is on for the administrator, tested in a private window. Recovery keys are on paper. Neither the keys nor the secret should live only in the password manager, because that runs on this host.
- The QR code showed as colored lines, probably the browser's fingerprinting protection (inferred), so the secret was typed into the authenticator by hand.

## Backups

| Item | Setting |
|---|---|
| Target | An SMB share on the NAS, with its own non-admin account that reaches only that share |
| Job | Daily 02:00, all guests (new ones are included), snapshot mode, zstd |
| Retention | 7 daily, 4 weekly, set on the storage |
| Protection | NAS snapshots of the share, daily 05:00, kept 30 days |

Tested: a full job run finished OK, and the password manager VM was restored from it under a new ID. The copy's network card was removed before it started, so it could not clash with the original. Its database was there and the service came up healthy. The copy was then destroyed.

Limits: the archives are not encrypted and contain the guests' keys. The NAS volume is currently a single SSD. Alerts cannot be sent if the host itself is off or frozen.

Files that a guest keeps on a NAS share are not part of its archive (see [10 Documents](10-paperless.md)).

## Failure alerts

Two webhook targets (a phone push service and a chat channel) and one matcher: type `vzdump` and severity `error`. Successful backups stay quiet. The message is a fixed line with the severity only, so no host names or logs leave the network. The channel name and webhook address are secrets, kept in the password manager and in the targets' secret fields.

Tested: each target's test button, then a backup made to fail on purpose (`--script /bin/false`), which reached both.

## Verified

- Web UI reachable from the Trusted VLAN, which proves the VLAN and firewall path.
- End-to-end VLAN 35: a VM tagged 35 received a Media-VLAN DHCP lease (see the Jellyfin container doc).
- Host reaches the internet from the Servers VLAN (package refresh, ping).
- Bridge VLAN table shows the VLAN range on the bridge.

## Containers and firewall

- Services run as unprivileged LXC containers (Jellyfin, two Tailscale nodes, DNS server) rather than VMs. The DNS server is described in [08 DNS](08-dns.md). An earlier Jellyfin VM was deleted.
- Two services run as VMs (Debian with Docker) on the Servers VLAN: the password manager, for privacy and security isolation (decision D14, see [07 Vaultwarden](07-vaultwarden.md)), and Paperless (see [10 Documents](10-paperless.md)).
- Guests are named for the app and the type (decision D25): `jellyfin-ct`, `tailscale-media-ct`, `vaultwarden-vm`, `technitium-ct`, `tailscale-admin-ct`, `paperless-vm`.
- The datacenter firewall is on with Input DROP. Each container has its own firewall with narrow accept rules, for example Jellyfin's port from the gateway-allowed zones and from the Tailscale node only.
- Containers get DHCP leases plus fixed-IP reservations by MAC in the gateway.
- The VMs have the guest agent installed. With no SSH on them, `qm guest exec <id> -- <command>` from the node shell is the way to run commands in it.
- Shutdown order: shut down containers from the web UI, then the node.

## Not yet verified

- Hardware transcoding path for the media container; see the Jellyfin container doc.

## Planned

- RAM upgrade, monitoring (including a check from outside this host).
