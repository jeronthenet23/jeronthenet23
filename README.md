# Hey, I'm Jeremiah 👋

Homelab tinkerer and maker in Georgetown, CA. I run a self-hosted media, smart home and camera setup across two Dell boxes, print a lot on a Bambu Lab H2S, and volunteer with the fire department. On the air as **K6JRN** 📻.

## What I run

**Media**
- 🎬 **Emby**: media server, with NVENC hardware transcoding on an NVIDIA T400
- 📺 **Sonarr / Radarr**: TV and movies on TRaSH Guides profiles, preferring 4K WEB-DL with Dolby Vision and Dolby Atmos
- ⬇️ **SABnzbd** for Usenet, plus **qBittorrent** behind a VPN kill switch (Gluetun) as a fallback, with **Prowlarr** managing indexers
- 📡 **Threadfin**: curated live TV channels into Emby
- 📚 **LazyLibrarian, Audiobookshelf, Kavita**: ebooks and audiobooks, with nightly loudness leveling for the audiobooks

**Smart home and cameras**
- 📷 **UniFi Protect**: 9 cameras, including the 3D printer
- 🏠 **Scrypted**: brings the Protect cameras into Apple Home, running on a separate GPU box
- 🔌 **Homebridge**: everything else in HomeKit (Ring, Govee, Tuya, a coop controller)
- 🖨️ **Bambu Lab H2S + AMS**: live camera with a data overlay in Protect, encoded on the GPU

**Radio**
- 📻 **K6JRN**: amateur radio operator
- 📡 **MeshCore**: a self-hosted web bridge for off-grid LoRa mesh chat, with health monitoring for my local repeater

**Infrastructure**
- 🐳 **Docker** with Compose and Portainer
- 🔒 **Caddy**: HTTPS on the LAN with a Let's Encrypt wildcard certificate (Cloudflare DNS)
- 🌐 **Cloudflare Tunnel** for the public site, with no open ports on a Starlink connection
- 📈 **Uptime Kuma** with push alerts, plus **Homepage** as the dashboard
- 🛡️ **ClamAV** scanning everything that gets downloaded
- 🔔 **Notifiarr**: Discord notifications and TRaSH profile sync

## Hardware

- **Dell PowerEdge R720**: 2× Xeon E5-2690 (32 threads), 188 GB RAM, NVIDIA T400, about 48 TB of storage
- **Dell Precision 5820**: Xeon W-2223 and Quadro P620, for VMs and the camera hub
- **UniFi**: UDM Pro, USW Pro Max, U7 access points
- **Bambu Lab H2S** with AMS

## Projects

- [**bambu-protect-overlay**](https://github.com/jeronthenet23/bambu-protect-overlay): fork of [mtnears/bambu-protect-overlay](https://github.com/mtnears/bambu-protect-overlay), which brings Bambu printer cameras into UniFi Protect with live print data burned into the video. My contributions:
  - Linux / Debian / OMV networking docs (#3, merged upstream)
  - an NVIDIA NVENC encoding guide, the Linux ARP-flux fix, and idle heaters shown as "(off)" (#4)
  - MakerWorld model titles on the overlay's Job line (#5)
- [**sonarr-season-cleanup**](https://github.com/jeronthenet23/sonarr-season-cleanup): unmonitors and deletes older seasons in Sonarr, so only the latest season stays on disk
