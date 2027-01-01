# 08 DNS (Technitium)

## Goal

One DNS server for the whole network that resolves names itself, filters ads and known-bad domains for every device, and logs what each device asks for. Filtering is done in DNS, not in the firewall (decision D19).

## Placement

- An unprivileged Debian 13 LXC container on the Servers VLAN, with a static address outside the DHCP pool. One core, 2 GB RAM (raised from 1 GB; about 200 MB was in use with both block lists loaded, so it can be lowered later), 512 MB swap, 8 GB disk, nesting on, starts on boot.
- Technitium DNS Server 15.6.2, installed with the vendor's installer after reading the whole script. The installer adds a .NET runtime, stops `systemd-resolved` and points the container's own resolver at itself.
- No root password is set. Access is through the hypervisor (`pct enter`). SSH is masked, both the service and its socket (see the build log: the socket alone kept port 22 open).
- The container's own Proxmox firewall is on, inbound default drop. DNS (TCP/UDP 53) is accepted from the VLAN address range; the console (TCP 5380) from Trusted and from the admin forwarder only. Tested: a ping is dropped, lookups from the admin PC work, the TV's apps work, and the console loads from the PC and over the tailnet. A new network outside that range, including the default one, needs a rule here before it can use this server.
- A snapshot taken before installing the server exists and is deleted once everything has been proven.

## Server settings

- DNSSEC validation on. A signed domain returns the authenticated-data flag; a deliberately broken one returns SERVFAIL (both tested).
- Full recursion from the root servers. No forwarders and no proxy, so no single upstream provider sees every query. Encrypted forwarding is a possible later change; if used, the DNS server must be exempt from any "block outbound DNS" rule.
- Recursion is allowed for private networks only, QNAME minimization is on, IPv6 transport is off.
- Per-client rate limits are at their defaults. Every client must query the DNS server directly, not through the gateway; otherwise they would share one limit and per-device rules would not work.
- The web console is plain HTTP on its port for now (HTTPS is planned), reachable only from Trusted through a named firewall rule. The default admin password is changed and the new one is in the vault.
- Automatic updates of the server are off; update checks stay on, so updates are deliberate. Apps are updated by hand too.

## Filtering

- App: Advanced Blocking. It works on its own, independent of the server's built-in blocking settings, so all filtering is kept in the app.
- Block lists (refreshed every 24 hours): HaGeZi Pro++ (about 264,000 domains at the time of the check) and HaGeZi Threat Intelligence Feeds, Medium tier (about 300,000 domains). Ultimate was judged too likely to break sites.
- Applied to every client except the NAS group. The NAS group has no lists yet (see below).
- Blocked names answer NXDOMAIN. Blocking a name also blocks its subdomains (tested).
- Measured cost of both lists: about 100 MB of extra memory.
- A shipped example configuration was live right after install (it blocked a test domain for everyone). It was replaced with a reviewed baseline before anything depended on it.
- Allow-listing a false positive: add the name to the `allowed` list in the app's configuration.
- Not verified: whether Pro++ includes the OISD sources (the list's own header does not say).

## Query log

- App: Query Logs (SQLite). Kept 7 days or 500,000 records, whichever comes first.
- Privacy: the log records every name every device asks for. It is not backed up and is reachable only through the console.
- Use: filter by client address to see what one device contacts (this is how the NAS's destinations are being found).

## Rollout

| Network | Uses this DNS | How |
|---|---|---|
| Servers | Yes | Gateway DHCP hands out the DNS address (Auto DNS off) |
| Trusted | Yes | Same, plus a firewall rule |
| Media | Yes | Firewall rule, DHCP change, container reboot |
| TVs | Yes | Firewall rule, DHCP change, switch port set to the TVs network |
| IoT, Guest | Set, untested | Firewall rule and DHCP change; network isolation on. No device until there is an access point |
| Default | Not yet | One at a time: firewall rule, DHCP change, test |
| Cameras, Printer | Optional | Internet is already blocked for both |

## Firewall

| Rule | From | To | Ports | Purpose |
|---|---|---|---|---|
| Trusted to DNS console | Trusted | Servers (DNS server only) | TCP 5380 | Web console |
| Trusted to DNS | Trusted | Servers (DNS server only) | TCP/UDP 53 | Name resolution |

| Media to DNS | Media | Servers (DNS server only) | TCP/UDP 53 | Name resolution |
| TVs to DNS | TVs | Servers (DNS server only) | TCP/UDP 53 | Name resolution |
| Guest to DNS | Guest | Servers (DNS server only) | TCP/UDP 53 | Name resolution |
| IoT to DNS | IoT | Servers (DNS server only) | TCP/UDP 53 | Name resolution |

Devices on the Servers network reach it without a rule because they are in the same zone.

## NAS block

About four days of logs showed the NAS looking up only four names, all the vendor's (two domains): mostly a NAT-traversal host, then an online API, a relay gateway and a file service. No time-server names appeared. Both vendor domains are now in the `blocked` list of the NAS group, so only the NAS is affected. The log shows its lookups answered as blocked, and its local web page still loads.

- Limit: this stops lookups by name only. A firewall rule now also blocks the NAS from the internet (see [firewall policy](02-firewall-policy.md)), so updating means lifting both.

## TV findings

The smart TV tried to reach a third-party content-recognition service (it identifies what is on screen for advertising) and a logging host. The block lists refused both, and the TV's apps work. The service is also switched off in the TV's own settings.

## What DNS filtering cannot do

- Ads served from the same domain as the content (YouTube, many streaming apps) are not blocked.
- A device with its own hard-coded or encrypted DNS ignores the DHCP setting. Windows had a manually set public resolver with encrypted DNS that overrode DHCP, and one browser had "secure DNS" on; both had to be found and turned off. A firewall rule that blocks outbound port 53 and 853 except from the DNS server is an optional, separate step. Blocking DNS-over-HTTPS is harder and not verified for this gateway version.
- Phones away from home do not use this server unless Tailscale is later set to.
- Some false positives will happen and need allow entries.

## Verified

- Resolution and DNSSEC from the hypervisor, and resolution from the admin PC.
- A known ad domain returns NXDOMAIN from the admin PC; an unlisted domain resolves.
- Media containers resolve names and have a known ad domain refused; the media server loads at home and over the tailnet. The TV resolves, streams and signs in to the media server.
- The NAS appears in the query log after the Servers network switched; the admin PC's real browsing appears, with tracking hosts blocked and the site's own hosts resolving.

## Planned

- Check the NAS update function with the block in place.
- Switch the remaining networks one at a time.
- A blocked-sites list per device group, set when the list is chosen.
- An internal zone (`home.arpa`) with names for the infrastructure, and reverse records.
- HTTPS for the console.
- Optional: block outbound DNS from everything except the DNS server.
