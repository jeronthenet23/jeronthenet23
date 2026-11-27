# Hey, I'm Jeremiah 👋

Homelab tinkerer and maker in Georgetown, CA. I run a self-hosted media, smart home and camera setup across two Dell boxes, print a lot on a Bambu Lab H2S, and volunteer with the fire department. On the air as **K6JRN** 📻.

## What I run

**Media**
- 🎬 **Emby**: media server, with NVENC hardware transcoding on an NVIDIA T400
- 📺 **Sonarr / Radarr**: TV and movies on TRaSH Guides profiles, preferring 4K WEB-DL with Dolby Vision and Dolby Atmos
- ⬇️ **SABnzbd** for Usenet, with **Prowlarr** managing indexers
- 📡 **Threadfin**: curated live TV channels into Emby
- 📚 **LazyLibrarian, Audiobookshelf, Kavita**: ebooks and audiobooks, with nightly loudness leveling for the audiobooks

**Smart home and cameras**
- 📷 **UniFi Protect**: 10 cameras, including the 3D printer
- 🏠 **Scrypted**: brings the Protect cameras into Apple Home, running on a separate GPU box
- 🔌 **Home Assistant**: lights, shades, showers, garage doors, Ring alarm, Govee and Tuya devices, bridged into Apple Home
- 🖨️ **Bambu Lab H2S + AMS**: live camera with a data overlay in Protect, encoded on the GPU

**Radio**
- 📻 **K6JRN**: amateur radio operator
- 📡 **MeshCore**: a self-hosted web bridge for off-grid LoRa mesh chat, with health monitoring for my local repeaters
- 🎛️ **Ettus USRP E312**: software-defined radio for a county fire and law scanner (see El Dorado Radio below)

**Infrastructure**
- 🐳 **Docker** with Compose and Portainer
- 🔒 **Caddy**: HTTPS on the LAN with a Let's Encrypt wildcard certificate (Cloudflare DNS)
- 🌐 **Cloudflare Tunnel** for the public site, with no open ports on a Starlink connection
- 📈 **Uptime Kuma** with push alerts, plus **Homepage** as the dashboard, with a server health panel (temperatures in °F, load, disks) that turns yellow or red at set limits
- 🛡️ **ClamAV** scanning everything that gets downloaded
- 🔔 **Notifiarr**: Discord notifications and TRaSH profile sync
- 🗺️ **Docs as code**: network map and a one-page "everything" drawing generated from Python, rebuilt after every change

## Hardware

- **Dell PowerEdge R720**: 2× Xeon E5-2690 (32 threads), 188 GB RAM, NVIDIA T400, about 48 TB of storage
- **Dell Precision 5820**: Xeon W-2223 and Quadro P620, for VMs and the camera hub
- **UniFi**: UDM Pro, USW Pro Max, U7 access points
- **Bambu Lab H2S** with AMS
- **Ettus USRP E312** software-defined radio

## Projects

- [**Double W Works**](https://print.k6jrn.net): a family 3D printing service. Upload an STL or 3MF and get a real quote from the slicer, with a live progress bar, then pay with PayPal. Customer accounts support passkeys and authenticator apps, re-ordering, and a parts library. Built with Flask and Bambu Studio's command-line slicer.
- [**El Dorado Radio**](https://eldorado-radio.com) (coming soon): live fire and law scanner audio for El Dorado County. An Ettus E312 with a custom RFNoC FPGA image tunes the channels in hardware and feeds rdio-scanner.
- [**bambu-protect-overlay**](https://github.com/mtnears/bambu-protect-overlay) (by [mtnears](https://github.com/mtnears)): brings Bambu printer cameras into UniFi Protect, with live print data burned into the video. My contributions:
  - an NVIDIA NVENC encoding guide, the Linux ARP-flux fix, and idle heaters shown as "(off)" (#4)
  - MakerWorld model titles on the overlay's Job line (#5)
  - testing and debugging the GPU-composited HUD on an NVIDIA T400 (the fixes landed in #8 and #10)
- **Five Alarm BBS**: a Synchronet bulletin board you can reach by telnet, SSH, the web, or a real dial-up modem over VoIP, on DOVE-Net and applying to FidoNet
- [**sonarr-season-cleanup**](https://github.com/jeronthenet23/sonarr-season-cleanup): unmonitors and deletes older seasons in Sonarr, so only the latest season stays on disk
