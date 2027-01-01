# 09 Roadmap

## Next, in order

1. Finish firewall cleanup: turn off the gateway's cloud remote access once the tailnet path works in the preferred phone browser.
2. A UPS with clean shutdown, once one is bought (skipped for now).
3. DNS extras left over: HTTPS console. Skipped for now: a blocked-websites list, local names, and the default network (nothing is on it).
4. Hardware: 512 GB NVMe in the free slot and a second memory module (32 GB DDR4-3200 SODIMM suggested, 48 GB total). NAS drives after that.
5. Before real documents: a second copy of the NAS document share and encryption for it and the backups.

## Then, services

| Service | Purpose | Placement |
|---|---|---|
| Portainer (Paperless-ngx is running, see [10 Documents](10-paperless.md)) | Container management | The Paperless VM |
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
