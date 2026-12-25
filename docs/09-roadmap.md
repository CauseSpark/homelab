# 09 Roadmap

## Next, in order

1. Finish firewall cleanup: firewall the admin forwarder, test that the second user is refused, review gateway analytics and cloud remote access, decide on a NAS internet block, firewall the password manager VM.
2. Blocked-websites list (still to be chosen) and DNS extras: default network, local names, HTTPS console.
3. Small checks: TV switch port, TV vendor recognition service off, restore drill from the offline USB.
4. Automatic hypervisor backups to the NAS with a test restore, then a UPS with clean shutdown.
5. Hardware: 512 GB NVMe in the free slot and a second memory module (32 GB DDR4-3200 SODIMM suggested, 48 GB total). NAS drives after that.

## Then, services

| Service | Purpose | Placement |
|---|---|---|
| Paperless-ngx, Portainer | Documents and receipts; container management | Own VM, not on the password manager VM |
| Netdata, Uptime Kuma | Host metrics (no cloud, telemetry off); uptime checks | Host and a tools VM |
| Jellyfin extras | Theme, Media Bar, Intro Skipper; Moonfin and Wholphin TV clients to test | Media container |
| iSponsorBlockTV | Skips sponsor segments on the TV's YouTube app | Tools VM |
| Radarr, Sonarr, Bazarr, Seerr | Media library management and requests | Own VM, after drives |
| Immich | Photos, shared with the second user | After drives |
| Homepage | Dashboard with sign-in | Last |

## Later

- UniFi access point, so wireless devices land on their VLANs.
- Cameras and Frigate.
- ISP gateway passthrough and default-network renumber (outage and lockout risk).
- Off-site encrypted backup and a second DNS server.
