# 06 Tailscale (remote access)

## Goal

Remote access with no open inbound ports. Devices reach services only over the tailnet, and the tailnet policy is default deny.

## Tailnet

- Personal plan, identity provider with MFA, manual device approval on.
- Policy file is a single grant: members can reach only their own devices (`autogroup:member` to `autogroup:self`). The default "allow all" rule and the Tailscale SSH rule were removed.
- Two narrow grants were added for the second household member: HTTPS (TCP 443) to the password manager node, and TCP 8096 to the media node. Grants name the account as the source and a node address plus one port as the destination. Photo-library access is added when that node exists.
- The second user was invited as a member of this tailnet. An invite takes a seat and is limited by the grants; sharing a node would instead need her own tailnet. Her phone first created a separate tailnet and was moved to the invited one. Whether the policy restricts a shared-in recipient is still unverified, because an invite was used.
- Tailscale has no passwords of its own: sign-in is the owner's Google account. That account is therefore the root of trust (admin console, policy, device approval). It has a vault-generated password, 2-step verification and recovery codes on paper. See [decisions](decisions.md) D17.
- Key expiry is disabled on server nodes so they do not drop off the tailnet.
- MagicDNS is on (Override DNS servers stays off) and HTTPS certificates are enabled, because the password manager needs HTTPS. Enabling certificates publishes node and tailnet names to the public Certificate Transparency log.

## `ts-media` node (CT 102, `tailscale-media-ct`)

Before the two containers were renamed in Proxmox, automatic machine naming was turned off for both nodes, so a restart cannot change their tailnet names.

A small unprivileged LXC on the Media VLAN that joins the tailnet and forwards one TCP port to Jellyfin.

| Item | Value |
|---|---|
| Resources | 1 core, 512 MB RAM, 4 GB disk |
| Features | `keyctl=1`, `nesting=1`, plus `/dev/net/tun` passthrough (required for Tailscale in an unprivileged LXC) |
| Network | Media VLAN tag, container firewall on (Input DROP), fixed-IP reservation |
| Start at boot | Yes |
| Forwarding | `tailscale serve --bg --tcp=8096 tcp://<jellyfin-ip>:8096` (raw TCP; a remote target works, though the docs only show localhost) |

Why a separate node instead of putting Tailscale on the Jellyfin container: shares go to a node, so family can be given just this one small node and nothing else. Whether the tailnet policy governs access for a shared recipient is unverified and will be tested before relying on it.

## `ts-admin` node (CT 105, `tailscale-admin-ct`)

A second small unprivileged LXC, on the Servers VLAN, that forwards admin pages to the owner's devices. Key expiry is disabled.

| Page | Forward | State |
|---|---|---|
| Proxmox | `tailscale serve --bg --tcp=8006 tcp://<hypervisor-ip>:8006` | Works from a phone on cellular |
| DNS console | `tailscale serve --bg --tcp=5380 tcp://<dns-ip>:5380` | Works from a phone on cellular |
| Gateway | `tailscale serve --bg --tcp=443 tcp://<gateway-ip>:443` | Works from one phone browser; another reports it cannot connect (cause not identified). Needs the firewall allow rule |
| NAS | raw TCP on 9443 | Removed: the NAS is managed from the PC. See [04 NAS](04-nas.md) |

The tailnet policy already limits members to their own devices and the second user has no grant to this node, so no policy change was needed. Tested: the second user's phone loads Jellyfin and is refused on the admin pages.

Container firewall: on, Input DROP with no allow rules (the forwarder only makes outbound connections). Tested: a ping answered before and was lost after, and the pages still load over the tailnet.

The gateway sign-in over this path uses a local admin account and shows a certificate warning, because the gateway's certificate does not match the tailnet address.

## Password manager node

The Vaultwarden VM is its own node. `tailscale serve --bg --https=443` proxies the tailnet HTTPS name to loopback on the VM; it persists across reboot and is tailnet-only (not Funnel). See [07 Vaultwarden](07-vaultwarden.md). A grant for the second user (TCP 443 only) is in place; the photo library comes later.

## Client settings

- iPhone: VPN On Demand set to Always for both Wi-Fi and cellular. Only one VPN app can use On Demand at a time. Exit nodes and local-network access stay off.
- Tested: Wi-Fi off, phone on cellular, Jellyfin sign-in page loads over the tailnet.

## Notes

- Over the tailnet, Jellyfin sees remote clients as the `ts-media` address.
- At home, the tailnet path may relay instead of going direct; `tailscale ping` shows which.
- The Mullvad add-on is parked.

## Still to do

- Install on the other personal devices (the second user's phone is done).
- Family share and TV client (check TV support first).
