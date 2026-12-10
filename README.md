# homeserver-docker
A Self-Hosted Debian homeserver with Docker and Tailscale
# Dell Latitude E6400 Home Server

Turning an aging laptop that would otherwise end up as e-waste into a lightweight, 24/7 headless Linux home server running containerized services and private remote access.

## Why This Build?
Instead of letting an older Intel Core 2 Duo machine with 2 GB of RAM gather dust or become e-waste, repurposing it as a headless server handles everyday self-hosted tasks reliably on minimal power and hardware overhead.

## Hardware & Networking
- **Machine:** Dell Latitude E6400
- **CPU / RAM:** Intel Core 2 Duo, 2 GB RAM
- **OS:** Headless Linux
- **Remote Access:** Tailscale (private mesh VPN for access from anywhere without exposing ports)

## Services Running
- **AdGuard Home:** Network-wide DNS sinkhole and ad blocker
- **Navidrome:** Self-hosted personal music streaming server
- **FileBrowser:** Web-based file management and direct transfers
- **playlistdl:** Automated playlist and media downloading utility



### Service Dashboards
<img width="950" height="524" alt="Screenshot 2026-12-10 173838" src="https://github.com/user-attachments/assets/f3be6450-744e-4a2a-af8a-efabda35b83d" />
<img width="959" height="483" alt="Screenshot 2026-12-10 173910" src="https://github.com/user-attachments/assets/4b7948fc-6fbc-4185-b531-41a62f5abeeb" />
<img width="950" height="533" alt="Screenshot 2026-12-10 173927" src="https://github.com/user-attachments/assets/c054f7e3-4677-4ca7-bf0b-c149d9171ded" />



## Running Lean on 2 GB RAM
- No desktop environment or GUI running on the host OS.
- All applications run in isolated Docker containers defined in `docker-compose.yml`.
- Sensitive credentials and tokens are stripped from public configuration files.
