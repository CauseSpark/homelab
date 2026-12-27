# 09 Roadmap

## Next, in order

1. Finish firewall cleanup: turn off the gateway's cloud remote access once the tailnet path works in the preferred phone browser.
2. A notification for failed backups, then a UPS with clean shutdown.
3. DNS extras left over: HTTPS console, the DNS container's firewall. Skipped for now: a blocked-websites list, local names, and the default network (nothing is on it).
4. Hardware: 512 GB NVMe in the free slot and a second memory module (32 GB DDR4-3200 SODIMM suggested, 48 GB total). NAS drives after that.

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
