# 02 Firewall policy

## Model

Zone-based firewall on the gateway. Custom zones default to **Block All** between each other and **Allow All** toward the internet and the gateway. Each allow rule is narrow (one source zone, one destination zone, specific TCP ports) and includes automatic return traffic, so no reverse rule is needed.

## Custom allow rules

| Rule | From | To | Ports | Purpose |
|---|---|---|---|---|
| Trusted to Servers admin | Trusted | Servers | TCP 22, 443, 8006 | SSH, HTTPS and the Proxmox web UI |
| Trusted to Servers NAS UI | Trusted | Servers | TCP 9443 | NAS web UI, HTTPS only |
| Trusted to NAS SMB | Trusted | Servers (NAS address only) | TCP 445 | File shares from the admin PC |
| Trusted to Media Jellyfin | Trusted | Media | TCP 8096 | Jellyfin from admin PC |
| TVs to Media Jellyfin | TVs | Media | TCP 8096 | Jellyfin from smart TVs |
| Trusted to Printer print | Trusted | Printer | TCP 631, 9100 | Printing |
| Trusted to DNS console | Trusted | Servers (DNS server only) | TCP 5380 | DNS server web console |
| Trusted to DNS | Trusted | Servers (DNS server only) | TCP/UDP 53 | Name resolution |
| Media to DNS | Media | Servers (DNS server only) | TCP/UDP 53 | Name resolution |
| TVs to DNS | TVs | Servers (DNS server only) | TCP/UDP 53 | Name resolution |
| Servers to Cameras RTSP | Servers | Cameras | TCP 554 | Future NVR pulling camera streams |

## Internet blocks

| Rule | Effect |
|---|---|
| Block Cameras subnet internet access | Cameras cannot reach the internet |
| Block Printer subnet internet access | Printer cannot reach the internet |

These rules exist but have not been tested with real devices yet, and I have not verified their order relative to the broad "allow to external" behavior of the zones.

## Address-pinned rules

The NAS UI and SMB rules match a single destination address. When the NAS came back from a reset on a different address, they dropped its traffic without any error (connections timed out). The fix was a gateway reservation for the old address, not a rule edit. A timeout rather than a refusal points to a firewall drop.

## Per-container rules (Proxmox)

A second layer sits inside the hypervisor. The Jellyfin container accepts its web port only from the Trusted and TVs zones and from the Tailscale node. This was tested blocked before the rule and open after.

## Principles

1. Default deny between zones. Every exception is a named rule with a documented reason.
2. Allow by destination service (port), not by whole zone.
3. Management interfaces are reachable only from the Trusted zone.
4. Devices that do not need the internet (cameras, printer) are blocked from it.
5. Temporary rules get a name that says so, and are tightened once their job is done. Example: the NAS UI rule first allowed 9999 and 9443 during setup, then was narrowed to 9443 once HTTPS was confirmed.

## To do

- DNS rules for each remaining zone as it is switched to the internal resolver (see [08 DNS](08-dns.md)).
- Tighten the source of the NAS UI and DNS rules, which currently match any address in Trusted.
- Optional, last: block outbound DNS (53, 853) from everything except the DNS server.
- Test the Cameras and Printer internet blocks with real devices.
- Media to NAS rule for the media share.
- Tighten the broad Trusted to Servers admin rule.
- The NAS's vendor domains are blocked in DNS. Decide whether to also block its internet access in the firewall, which would stop traffic sent straight to IP addresses.
- Review the gateway's own settings: analytics level, and whether any cloud remote access should stay enabled.
