# 02 Firewall policy

## Model

Zone-based firewall on the gateway. Custom zones default to **Block All** between each other and **Allow All** toward the internet and the gateway, with the gateway's admin ports then blocked by name (below). Each allow rule is narrow (one source zone, one destination zone, specific TCP ports) and includes automatic return traffic, so no reverse rule is needed.

## Custom allow rules

| Rule | From | To | Ports | Purpose |
|---|---|---|---|---|
| Trusted to Servers admin | Trusted | Servers (hypervisor only) | TCP 8006 | Proxmox web UI |
| Trusted to Servers NAS UI | Trusted | Servers | TCP 9443 | NAS web UI, HTTPS only |
| Trusted to NAS SMB | Trusted | Servers (NAS address only) | TCP 445 | File shares from the admin PC |
| Trusted to Media Jellyfin | Trusted | Media (Jellyfin only) | TCP 8096 | Jellyfin from admin PC |
| TVs to Media Jellyfin | TVs | Media (Jellyfin only) | TCP 8096 | Jellyfin from smart TVs |
| Trusted to Printer print | Trusted | Printer | TCP 631, 9100 | Printing |
| Trusted to DNS console | Trusted | Servers (DNS server only) | TCP 5380 | DNS server web console |
| Trusted to DNS | Trusted | Servers (DNS server only) | TCP/UDP 53 | Name resolution |
| Trusted to Paperless | Trusted | Servers (document VM only) | TCP 8000 | Document web UI |
| Trusted to Portainer | Trusted | Servers (Portainer VM only) | TCP 9443 | Container management UI |
| Trusted to Uptime Kuma | Trusted | Servers (uptime VM only) | TCP 3001 | Uptime check UI |
| Uptime Kuma to Jellyfin | Servers (uptime VM only) | Media (Jellyfin only) | TCP 8096 | Health check |
| Media to DNS | Media | Servers (DNS server only) | TCP/UDP 53 | Name resolution |
| TVs to DNS | TVs | Servers (DNS server only) | TCP/UDP 53 | Name resolution |
| Guest to DNS | Guest | Servers (DNS server only) | TCP/UDP 53 | Name resolution |
| IoT to DNS | IoT | Servers (DNS server only) | TCP/UDP 53 | Name resolution |
| Servers to Cameras RTSP | Servers | Cameras | TCP 554 | Future NVR pulling camera streams |

## Internet blocks

| Rule | Effect |
|---|---|
| Block Cameras subnet internet access | Cameras cannot reach the internet |
| Block Printer subnet internet access | Printer cannot reach the internet |
| Block NAS to internet | The NAS address cannot open connections to the internet |

The printer block is confirmed working (the rule shows recent hits). The camera block is untested until there is a camera.

The NAS block was tested: its update check fails, its web page still loads from the admin PC, and other devices are unaffected. It matches an IPv4 address, so IPv6 was checked too and is off on the Servers network. To update the NAS, pause the rule, update, and turn it back on.

## Gateway admin blocks

The zone matrix showed every custom zone allowed to reach the gateway itself, and a request from the Servers network to the gateway's web page was answered. One rule per source zone now blocks TCP 22, 80 and 443 to the gateway, leaving DNS and DHCP alone.

| Source zone | State |
|---|---|
| Servers | Tested: the request times out (except from the admin forwarder, below), Trusted still loads the console |
| TVs | Added; TV apps still work |
| Printer | Added; printing still works |
| Guest, IoT | Added; no device to test with |
| Media | Added; Jellyfin still loads over the tailnet |
| Cameras | Added; no camera to test with |

The gateway warns that such a rule may break management traffic. It is safe here only because each rule names one non-management zone and three TCP ports.

One exception: the admin forwarder's single address may reach TCP 443 on the gateway. The allow rule must sit above the Servers block. Tested: the forwarder gets an answer while the hypervisor still times out.

## Address-pinned rules

The NAS UI and SMB rules match a single destination address. When the NAS came back from a reset on a different address, they dropped its traffic without any error (connections timed out). The fix was a gateway reservation for the old address, not a rule edit. A timeout rather than a refusal points to a firewall drop.

An allow rule tied to an address also depends on nothing else getting that address. The Servers DHCP pool started on the admin forwarder's static address and was moved (see [network design](01-network-design.md)).

## Per-guest rules (Proxmox)

A second layer sits inside the hypervisor. The Jellyfin container accepts its web port only from the Trusted and TVs zones and from the Tailscale node. This was tested blocked before the rule and open after.

The admin forwarder and the password manager VM drop all unsolicited inbound traffic and have no allow rules, because both are reached over connections they start themselves. Each was tested with a ping that answered before and was lost after. The password manager still signed in from a phone, and a manual backup still produced both copies.

The DNS server container also drops inbound traffic except DNS from the VLANs and its console from Trusted and the admin forwarder (see [08 DNS](08-dns.md)).

The document VM drops inbound traffic except its web port from Trusted (see [10 Documents](10-paperless.md)).

## Principles

1. Default deny between zones. Every exception is a named rule with a documented reason.
2. Allow by destination service (port), not by whole zone.
3. Management interfaces are reachable only from the Trusted zone.
4. Devices that do not need the internet (cameras, printer) are blocked from it.
5. Temporary rules get a name that says so, and are tightened once their job is done. Example: the NAS UI rule first allowed 9999 and 9443 during setup, then was narrowed to 9443 once HTTPS was confirmed.

## To do

- DNS for the default network (see [08 DNS](08-dns.md)); test Guest and IoT once there is an access point.
- Test the gateway blocks for Guest, IoT and Cameras once there are devices.
- Tighten the source of the NAS UI and DNS rules, which currently match any address in Trusted.
- Optional, last: block outbound DNS (53, 853) from everything except the DNS server.
- Test the Cameras internet block with a real camera.
- Media to NAS rule for the media share.
- Turn off the gateway's cloud remote access (see [decisions](decisions.md) D23).
