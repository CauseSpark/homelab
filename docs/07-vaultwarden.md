# 07 Vaultwarden (password manager)

> A one-minute timer on this VM sends an outbound heartbeat to the uptime checker. No inbound rule was added here (see [11 Monitoring](11-monitoring.md)).

## Goal

A self-hosted password manager reachable only over the tailnet, with encrypted off-box backups and a restore that has been tested.

## Placement

- A Debian 13 VM on the Servers VLAN running Docker and Tailscale. It is its own Tailscale node, with key expiry disabled and manual device approval on.
- The image is pinned to a specific version (1.37.5 at build time), not `latest`. Recheck the releases page before upgrading.

## Exposure

- The container port is bound to loopback only. Docker-published ports bypass the host firewall, so the bind address is the real control.
- `tailscale serve` terminates HTTPS on the tailnet name and proxies to loopback. This is Serve, not Funnel: nothing is published to the internet. The setting persists across a reboot (tested).
- Enabling Tailscale HTTPS certificates publishes the node name and tailnet name in the public Certificate Transparency log. Accepted, since the name by itself reaches nothing.
- Tailnet grants for a second user (Vaultwarden and photos only) are still to be written.

## Settings (non-secret)

```
image:   vaultwarden/server:<pinned version>
DOMAIN:  https://<node>.<tailnet>.ts.net
SIGNUPS_ALLOWED: "false"
ADMIN_TOKEN: from a mode-600 .env file (Argon2id hash)
ports:   127.0.0.1:8080:80
```

- Open signups were left on only until the first account existed, then turned off.
- More users are invited from the admin page. This works without an email server: the invited address then registers on the normal create-account page.
- Tested: an uninvited address is rejected ("Registration not allowed or user already exists"). The create-account link stays visible while email is not configured; that is expected.
- Do not press Save on the admin Configuration page. It writes a `config.json` that overrides the compose settings and can hold secrets in plain text.

## Accounts and second factor

- The master password is the one secret that is memorized and not stored in the vault.
- Two-step login uses an authenticator app. The recovery code is on paper and was tested by logging in from a fresh private window.
- Authenticator backup is reported as enabled in the phone's iCloud settings; the in-app toggle was not independently checked.

## Backups

- The database runs in SQLite WAL mode, so the database file is never copied directly. The application's own backup command writes a consistent copy.
- A daily systemd timer runs at 03:30 local time (missed runs catch up, with a short random delay). Each run:
  1. makes a database backup inside the container,
  2. archives it with the RSA key, `config.json`, attachments and sends if they exist,
  3. encrypts the archive with age to a public recipient,
  4. removes the plaintext database copy,
  5. keeps 14 local encrypted copies,
  6. mounts a dedicated NAS share, copies the file there, keeps 30, and unmounts.
- The VM holds only the age public key, so it cannot decrypt its own backups. The private key exists on paper in two places and is never kept with the backup drive. The paper copy was verified by typing it in and decrypting a backup.
- The NAS account used for backups can reach only its own share. The share has a daily snapshot schedule (30 days). Encrypted files are also copied to an offline USB drive by hand and need refreshing from time to time.
- Tested end to end: a scheduled run produced the local and NAS copies, and a restore from the NAS copy worked with the paper key.

## Hardening after the build

- SSH is disabled on the VM: the service is stopped and disabled, the authorized keys file is empty, the PC key pair was deleted and the host's known-hosts entries were removed.
- The way back in is the hypervisor's guest agent (`qm guest exec`). It was proven to work before SSH was turned off and again after a reboot.
- A disk-only Proxmox snapshot was taken once the service worked.
- A full reboot test passed: the container, the Serve setting and the timer all came back, and login worked.

## Users

- Two users are registered. Signups stayed off; the second user was invited from the admin page and registered with the invited address.
- Both have two-step login enabled with an authenticator app, and the admin page's user list shows both verified with 2FA on.
- The mobile app on both phones is pointed at the self-hosted server.
- Homelab passwords are moved in as each is rotated, with the vault entry and the device kept in step (see [decisions](decisions.md) D16). Done: Jellyfin admin, NAS admin, user and backup-share account, Proxmox root, the router's local admin and cloud owner account, the admin-page token (below), and the owner's identity-provider account.
- After the NAS reset (see [04 NAS](04-nas.md)), a manual backup run re-proved the NAS copy.
- The VM's hypervisor firewall drops unsolicited inbound traffic (DHCP allowed). Sign-in over the tailnet and a manual backup, local and NAS, both passed with it on.

## Admin page token

- The token lives only as an Argon2id hash in a root-only `.env` file; the password is in the vault.
- Rotation: the built-in hash command needs a terminal, so a small script on the VM gives it a pseudo-terminal, reads the new password from standard input, checks that a real hash came back, keeps a backup of `.env`, and replaces the file. The container is then recreated.
- Checked afterward: the running container's token starts with the hash prefix, the log shows no "plain text token" warning, and the admin page accepts the new password. The backup of the old file was then deleted.
- Never press Save on the admin page: the first save writes a config file that overrides the environment token. At rotation time that file did not exist.
- Changing the token does not end sessions that are already signed in.

## Not yet done or unverified

- A VM-level Proxmox firewall for this VM.
- File ownership (done): the install folder, the recipient-key file and the compose file now belong to root. They had belonged to the VM's user account, and owning the folder alone would have let that account replace root-owned files inside it. A manual backup run afterward still ended with local and NAS ok.
- Whether to switch the admin page off when it is not needed (undecided).
- Why an SSH attempt from the admin PC timed out rather than being refused (cause not identified).
- The VM user account's password sometimes fails on the first attempt (cause not identified).
- Kept on paper, not in the vault: the master password and the 2FA recovery code. A copy inside the vault would be unreachable exactly when it is needed.
- Whether the tailnet policy restricts shared-in recipients.
