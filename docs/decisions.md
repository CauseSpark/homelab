# Decisions

## D1. Zone-based firewall with default deny
**Context:** many device types with very different trust levels (admin PC, servers, cameras, TVs, guests).
**Decision:** one zone per role, Block All between zones, narrow allow rules.
**Trade-off:** more rules to maintain, but a compromised TV or camera cannot reach servers.

## D2. VPN-only remote access
**Decision:** no port forwarding. Remote access through Tailscale/WireGuard only; family reaches only the media node.
**Trade-off:** depends on a VPN client on each device, in exchange for zero inbound attack surface.

## D3. Servers and Media on separate VLANs
**Decision:** the Proxmox host lives on Servers; media VMs are tagged onto Media through a trunk port.
**Reason:** TVs and family devices only need the media service, not the infrastructure network.

## D4. NAS kept offline by design
**Decision:** skip all cloud and remote-access features, update manually, HTTPS-only UI from one zone.

## D5. Tighten temporary rules after setup
**Decision:** setup-time exceptions get their own named rule so they can be narrowed or removed. Example: the NAS UI rule dropped plain-HTTP access once HTTPS was confirmed working.

## D6. Renumber management network last
**Decision:** the default network and ISP passthrough are the highest lockout and outage risk, so they come last, with a rollback plan.

## D7. Containers over VMs for services
**Decision:** run Jellyfin and the Tailscale node as unprivileged LXC containers.
**Reason:** lighter, and the iGPU can be shared for transcoding without passthrough.
**Trade-off:** weaker isolation than a VM, so each container gets its own firewall and no extra privileges.

## D8. A dedicated Tailscale node per shared service
**Decision:** a small `ts-media` node forwards one port to Jellyfin; family would be shared only that node.
**Reason:** shares go to a node, not a service, so keeping it tiny limits what a recipient can reach.
**Trade-off:** one more container to maintain. Whether the policy file restricts shared recipients is unverified.

## D9. Password manager self-hosted, tailnet-only
**Decision:** Vaultwarden on the Servers VLAN, served over Tailscale HTTPS with no public exposure, encrypted backups to the NAS plus a USB drive, and a tested restore.
**Trade-off:** the vault is only as available as the server; clients cache the vault read-only for offline use.

## D10. Loopback bind plus Tailscale Serve for the vault
**Decision:** bind the container to loopback and let `tailscale serve` provide HTTPS on the tailnet. Do not use Funnel.
**Reason:** Docker-published ports bypass the host firewall; loopback plus Serve leaves nothing reachable except through the tailnet.

## D11. Backups encrypted with a public key; private key on paper only
**Decision:** the VM can encrypt but not decrypt its backups. The private key lives on paper in two places and never with the backup drive.
**Trade-off:** a restore needs the paper key typed in, in exchange for a compromised VM or stolen backup disk not exposing the vault.

## D12. Invite-only users
**Decision:** open signups off after the first account; further users are invited from the admin page.
**Trade-off:** an extra admin step per user, but no one reachable on the tailnet can self-register.

## D13. No SSH on the password manager VM
**Decision:** after the build, SSH is disabled and keys removed; maintenance goes through the hypervisor's guest agent.
**Reason:** removes a login path to the machine holding the vault. The agent route was verified before and after a reboot.

## D14. The password manager is a VM, not a container
**Decision:** Vaultwarden runs in its own VM (Debian with Docker), an exception to D7.
**Reason:** privacy and security. A VM has its own kernel and virtual disk, so it is isolated from the hypervisor and from the other services more strongly than an unprivileged container, which shares the host kernel. That matters most for the machine that holds every other secret.
**Trade-off:** more memory and disk than a container, and one more machine to patch.

## D15. Gateway reservation for the NAS address
**Context:** firewall rules and the backup script match one NAS address, and a reset put the NAS back on DHCP.
**Decision:** the gateway holds a fixed-IP reservation for the NAS in addition to any address set on the device, so a reset cannot move it.
**Trade-off:** one more place to keep in sync, but rules, scripts and docs keep working after a reset.

## D16. Rotate credentials through the vault and prove each with a fresh sign-in
**Decision:** a homelab credential is rotated by generating a 24-character letters-and-digits password in the vault, pasting it into the device, and signing in again from a new session before the old one is closed. Nothing is typed from memory or sent in chat.
**Reason:** a vault entry that never matched the device caused the NAS lockout.
**Trade-off:** no symbols, so a device cannot reject an unexpected character; length makes up for it.
**Handling:** a secret goes in as silent input (standard input or `read -rs`), never on a command line, in shell history, or in a screenshot.

## D17. The owner's identity-provider account is the root of trust
**Context:** the tailnet has no passwords of its own. Its admin console, policy and device approval sit behind the owner's Google login, which is also the recovery address for other accounts.
**Decision:** that account gets a vault-generated password, 2-step verification, and recovery codes on paper (not in the vault).
**Trade-off:** more care for one account, in exchange for protecting everything that trusts it.

## D18. Lockout stays off for the media server's only admin
**Context:** after repeated failures, a locked administrator cannot be unlocked from the web page. Recovery means stopping the service and editing its database.
**Decision:** leave lockout off for the admin and rely on a long random password, hiding the admin from login screens, and reachability limited to the LAN zones and the tailnet. Non-admin users keep a limit.
**Trade-off:** no automatic brake on guessing, accepted because guessing a long random password is not realistic and a self-inflicted lockout would be.

## D19. One DNS server for everything: Technitium
**Context:** the network needs filtering for every device, a log of what each device asks for, different rules for different devices (the NAS must be treated differently from a laptop), and internal names later.
**Decision:** a single Technitium DNS Server in its own container. It recurses from the root servers itself, validates DNSSEC, filters with the Advanced Blocking app, and will host the internal zone. No second filtering server and no gateway fallback DNS on the VLANs.
**Reason:** per-client groups, a query log, zones and clustering in one tool. A gateway as fallback resolver would bypass filtering and the NAS block whenever the primary was down.
**Trade-off:** if this container is down, name resolution on switched networks stops. Mitigations: start on boot, a snapshot, a clean baseline, and a second instance if it ever matters.

## D20. Block in DNS, enforce in the firewall only if needed
**Decision:** ads, threats and chosen websites are blocked in the DNS server's lists, per device group. Forcing devices to use it (blocking other resolvers at the firewall) is a separate, optional step, last.
**Reason:** DNS lists are easy to change, per device, and visible in the log. Firewall rules stay few and named.
**Trade-off:** a device with its own DNS setting can bypass the filter until that is closed; same-domain ads cannot be blocked this way.

## D21. A separate forwarder node for admin pages
**Context:** the owner wants admin pages from a phone. The media forwarder is the node shared with family.
**Decision:** a second small node on the Servers network forwards named ports, one per page. No subnet router and no open inbound port.
**Reason:** family access stays on a node that reaches only media, and each exposed page is listed explicitly. Second-factor sign-in was turned on for the hypervisor and the NAS first.
**Trade-off:** anyone holding the owner's unlocked phone reaches the admin sign-in pages.

## D22. The gateway console is for the trusted side only
**Decision:** block the gateway's TCP 22, 80 and 443 from each custom zone except Trusted, rather than changing the zones' whole gateway default.
**Reason:** DNS and DHCP keep working, and each rule is small enough to remove if something breaks.

## D23. Keep the gateway's cloud remote access until the tailnet path is complete
**Context:** the aim is VPN-only remote access. A tailnet forward to the gateway now works, but not from every phone browser.
**Decision:** leave cloud remote access on for now. The account has a second factor and recovery codes. Analytics is off and the remembered sign-in lasts one day.
**Trade-off:** one remote path to the gateway runs through the vendor's cloud until this is revisited.

## D24. Block the NAS from the internet
**Decision:** a firewall rule blocks all internet-bound traffic from the NAS, on top of the DNS block.
**Reason:** DNS blocking cannot stop traffic sent straight to addresses.
**Trade-off:** updates need the rule paused by hand, and new versions are not announced while it is on.

## D25. Name guests for the app and the type
**Decision:** every guest is `<app>-ct` or `<app>-vm`. Tailnet node names stay as they were.
**Reason:** the list shows what each one is at a glance, without breaking connections that use node names.

## D26. Apps and databases on the hypervisor, files on the NAS
**Decision:** large files go to a NAS share; the application and its database stay in the VM.
**Reason:** the hypervisor disk is small, and a database over a network share is a reliability risk.
**Trade-off:** the service depends on the NAS, and the guest backup no longer covers those files.

## D27. Put off encrypting backups and the document share
**Context:** backups to a file share cannot be encrypted by Proxmox; that needs Proxmox Backup Server. NAS folder encryption needs a manual unlock after an ordinary restart.
**Decision:** leave both unencrypted for now and load only test or non-sensitive documents.
**Trade-off:** revisit when the drives arrive, before anything sensitive goes in.

## D28. One VM per application where practical
**Decision:** give each new application its own small VM.
**Reason:** a fault or compromise stays with one application, and each can be restored alone.
**Trade-off:** more memory and more systems to update. Larger additions wait for the memory upgrade, and sizes get reviewed after a few days of real use.

## D29. Check the password manager with an outbound heartbeat
**Context:** the password VM accepts no inbound connections.
**Decision:** the VM pushes a heartbeat to the uptime checker only while its container is healthy.
**Reason:** nothing has to be opened on the most sensitive guest.
**Trade-off:** it proves the container is healthy, not that the tailnet path to it works.
