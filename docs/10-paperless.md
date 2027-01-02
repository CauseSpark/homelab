# 10 Documents (Paperless-ngx)

## Goal

Keep documents and receipts searchable on my own hardware, reachable only from the Trusted zone for now.

## Placement

The application and its database run in a VM on the hypervisor. The document files live on the NAS, because the hypervisor's disk is too small for them.

| Item | Value |
|---|---|
| VM | `paperless-vm` (VM 106): Debian 13, 2 cores, 4 GB RAM, 40 GB disk, static address on the Servers VLAN |
| Software | Docker 29.10.2, Compose 5.8.1; Paperless-ngx 3.6.3 (pinned), PostgreSQL 18, Valkey 9 |
| On the VM | Database, search index, consume and export folders |
| On the NAS | `media` (originals, archive copies, thumbnails) on an SMB share with its own non-admin account that reaches only that share |
| SSH | Not installed; commands run through the guest agent (`qm guest exec`) |

The database password and secret key were generated inside the VM into a root-only `.env` file. The NAS password was typed as hidden input and piped into a root-only credentials file.

## Access

- Gateway rule: Trusted to the VM's address, TCP 8000, placed above the block rule.
- VM firewall: Input DROP; TCP 8000 from the Trusted subnet only.
- Plain HTTP on the local network for now. No tailnet access yet.
- Also allowed by the VM firewall: TCP 9001 from the Portainer VM and TCP 8000 from the uptime checker (see [11 Monitoring](11-monitoring.md)).

## Start order

- The compose bind mount uses `create_host_path: false`, so the web container refuses to start without the share instead of writing documents to the VM disk.
- Docker is ordered after the share's mount unit (`Wants=` and `After=` in a drop-in). If the NAS is off, Docker still starts.
- If the NAS was off when the VM booted, reboot the VM once the NAS is back.

## Verified

- Web sign-in from the admin PC.
- A test document was processed and found by text search.
- A new upload appeared on the NAS share.
- After a VM reboot the web page loaded and the document was still there (the first reboot failed, see the build log).
- The NAS share has a daily snapshot plan (05:00, 30 days) and a first snapshot.
- The nightly backup included this VM. A restore to a spare ID with no network card started all three services, with the account and the document record present. The spare was then destroyed.

## Limits: test documents only for now

- The nightly Proxmox backup covers the VM, **not** the files on the NAS share.
- The share is on a single SSD. Its snapshots are on the same disk.
- Neither the share nor the backups are encrypted (decision D27).
