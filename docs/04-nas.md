# 04 NAS

## Intent

The NAS holds data, so it should expose as little as possible: no cloud account, no remote-access relay, no inbound internet path.

## Setup choices

| Choice | Decision |
|---|---|
| Network placement | Servers VLAN; the address is held by a fixed-IP reservation in the gateway (a reset showed the device itself falls back to DHCP), outside the dynamic pool |
| Accounts | Custom non-default admin account plus a separate non-admin account for everyday use; long unique passwords generated in the password manager (rotated after a lockout, see below) |
| Cloud / remote access / phone-app linking | Skipped |
| Telemetry ("improvement program") | Declined |
| Updates | "Notify me" instead of automatic install, so changes happen when I decide. Updated to UGOS 1.22.1.0022 |
| Two-factor sign-in | On, with an authenticator app. The emergency email was skipped; UGOS issues no backup codes |
| Web UI | HTTPS only; the firewall rule now allows only the HTTPS port (plain-HTTP closure still to be confirmed from the admin PC) |
| Storage pool | A temporary single-SSD Btrfs volume; the real pool waits for the drives |

## Phone access

The web UI is used from the PC only. Over the tailnet the PC loaded it, one phone browser returned "plain HTTP request was sent to HTTPS port" (cause not identified), and another showed the NAS's own message to use a PC browser or the vendor app. The app was not installed, to keep the NAS away from vendor services.

## Firewall

Only the Trusted zone can reach the NAS UI, and only on the HTTPS port. The NAS itself is blocked from the internet; this was tested (its update check fails, the web page still loads). See [firewall policy](02-firewall-policy.md).

## Reset recovery

The admin password was lost (a vault entry that was never applied) with no session open, so the NAS was recovered with the hardware reset.

- What worked: with the NAS on, hold a pin in the reset hole until it beeps, wait for the front light to go white, then sign in to the web UI with the built-in password-reset account and a blank password. The NAS then offers a password reset for an existing account. I heard two or three beeps and cannot say which reset level ran; the guidance I found was for sibling models, so treat the procedure as unverified for other units.
- Survived: the accounts, the backup share and its snapshots, the encrypted backups and the device name.
- Changed: the NAS fell back to DHCP and took a new address, which the pinned firewall rules did not match. A gateway reservation restored the old address (see [decisions](decisions.md) D15).
- Re-proved afterward: a manual backup run mounted the share, copied a new encrypted file and unmounted.
- Security note: a physical reset means anyone with physical access can set a new admin password. The data on the disks is untouched, so whether to encrypt the volume at pool creation is a live decision.

## Backup share for the password manager

- A dedicated shared folder with its own non-admin NAS account that can reach only that folder (shared folders are created in the Files app, not in Control Panel).
- The password manager VM mounts it over SMB only for the few seconds a backup runs. The VM and NAS share a VLAN, so this traffic is not firewalled between them.
- A snapshot schedule (daily 04:00, 30 days) covers the share and was re-checked after the reset. The Snapshot app works per shared folder and needs Btrfs.
- A second shared folder with its own snapshot plan (daily 03:00, 30 days) also exists; its purpose is not yet recorded here.
- The backup account's password was rotated after the reset. The VM's credentials file is rewritten from standard input, so the new value never appears in a command line, shell history or on screen, and a manual backup run proved it.
- UGOS apps (Files, Recycle Bin) show times in UTC even though the NAS clock is set to Eastern. The snapshot plans run on local time, which fits the "latest snapshot" ages.

## Document share

- A dedicated shared folder and non-admin account for Paperless; the document VM keeps it mounted.
- Folder encryption and the recycle bin were chosen off. Snapshot plan daily 05:00, 30 days, first snapshot taken.
- Only the application should rename, move or delete files in it.
- Folder encryption would need a manual unlock after an ordinary restart, so it was put off (decision D27).

## Not yet verified

- Outbound traffic: the gateway showed roughly 5 to 6 MB per day from the NAS to the internet. About four days of DNS logs showed only the vendor's names (NAT-traversal traffic, an online API, a relay and a file service), even with the vendor's remote-access, dynamic-DNS and cloud-account features off. Both vendor domains are now blocked for the NAS in DNS (see [08 DNS](08-dns.md)). It also pings public resolvers by address, which DNS cannot stop. A firewall rule now blocks its internet access as well, which also covers traffic sent to addresses.
- Whether the HTTPS-only setting and the update-notification setting survived the reset (the HTTPS UI itself loaded fine).
- Effect of the internet block on time sync. "Notify me" cannot see new updates while the block is on, so checking means pausing the rule.
- Behavior of the temporary NVMe drive in the storage wizard.

## Storage plan

- Four matching NAS-grade CMR drives. RAID 5 gives about three drives of usable space; RAID 6 gives two and survives two failures (to revisit before buying).
- Photo library and camera recordings live on the NAS; documents live there too; service configs and databases stay on the hypervisor.
- RAID is not a backup: a Btrfs snapshot schedule, a Recycle Bin test and an off-device backup come first.
- Risk: services that depend on the NAS (recordings) must not fill the hypervisor disk if the mount is missing.
- Clean shutdown goes through the NAS web UI, not the power button.

## Planned

- Storage pool on dedicated NAS-grade drives.
- UPS and clean-shutdown integration.
- Move the hypervisor backups (see [03 Proxmox](03-proxmox.md)) to the real pool.
