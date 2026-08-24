# Seerr *Arr Stack

This is a self-hosted media stack guide for Jellyfin + Seerr + the *Arr apps, based mostly on [AmbientNode's guide](https://ambientnode.uk/self-hosted-media-server-arr-stack-w-jellyfin), with extra fixes and troubleshooting notes.

---

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [1) Setup Users and SSH Access](#1-setup-users-and-ssh-access)
- [2) Connect, Format, and Mount a Second Drive](#2-connect-format-and-mount-a-second-drive)
- [3) Set Permissions](#3-set-permissions)
- [4) Restrict Port Access](#4-restrict-port-access)
- [5) Install Docker](#5-install-docker)
- [6) Deploy the Stack with Docker Compose](#6-deploy-the-stack-with-docker-compose)
- [7) Configure Apps](#7-configure-apps)
- [Troubleshooting](#troubleshooting)
- [Misc](#misc)

---

## Overview

> [!NOTE]
> This guide is written for a **2-drive setup**:
> - Drive 1: OS
> - Drive 2: media/content
>
> It is also recommended to run this on a VM.

---

## Prerequisites

- Ubuntu Server (**Ubuntu 24 LTS or newer** recommended)
- Install **OpenSSH** during Ubuntu setup

After setup, run:

```bash
sudo apt update && sudo apt -y upgrade
sudo apt -y install ca-certificates curl gnupg ufw
sudo reboot
```

---

## 1) Setup Users and SSH Access

> [!WARNING]
> If you make a mistake in this section, you may lock yourself out of SSH.

### Create users

Create two users:

- `jump`: SSH entry user

```bash
sudo adduser jump
```

- `arrsvc`: admin user (sudo + Docker user)

```bash
sudo adduser arrsvc
sudo usermod -aG sudo arrsvc
```

### Configure SSH key access

Generate and copy SSH keys:

```bash
# You will be prompted several times.
# You can usually press Enter for defaults, but read each prompt.
ssh-keygen -t ed25519 -C "arr-stack"
ssh-copy-id jump@YOUR_SERVER_IP
ssh-copy-id arrsvc@YOUR_SERVER_IP
```

> [!TIP]
> Find your server IP with: `ip a`

Secure SSH config:

```bash
# Edit /etc/ssh/sshd_config
sudo nano /etc/ssh/sshd_config
```

Set (or add) these values:

```text
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
PermitEmptyPasswords no
UsePAM yes
AllowUsers jump arrsvc
```

> [!WARNING]
> With `AllowUsers jump arrsvc`, only these two users can SSH into the server.

Restart SSH:

```bash
sudo systemctl restart ssh
```

> [!TIP]
> Keep your current SSH session open and test a second login first.

---

## 2) Connect, Format, and Mount a Second Drive

Identify your disks:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT,MODEL
```

Example output:

```text
NAME          SIZE TYPE FSTYPE MOUNTPOINT   MODEL
sda         465.8G disk
sr0          1024M rom
nvme0n1     238.5G disk
├─nvme0n1p1     1G part vfat   /boot/efi
└─nvme0n1p2 237.4G part ext4   /
```

Choose your second drive (media drive). In this guide, `sda` is used as an example.

### Format

> [!WARNING]
> This will **erase all data** on the selected drive.

```bash
sudo wipefs -a /dev/sda
sudo parted -s /dev/sda mklabel gpt
sudo parted -s /dev/sda mkpart primary ext4 0% 100%
sudo mkfs.ext4 -L content /dev/sda1
```

### Mount

Create mount point and get UUID:

```bash
sudo mkdir -p /mnt/content
sudo blkid /dev/sda1
```

Edit `/etc/fstab`:

```bash
sudo nano /etc/fstab
```

Add line:

```text
UUID=YOUR_UUID_HERE  /mnt/content  ext4  defaults,noatime  0  2
```

Mount and verify:

```bash
sudo mount -a
df -h | grep /mnt/content
```

### Create folders

```bash
sudo mkdir -p /mnt/content/{downloads,movies,series}
```

---

## 3) Set Permissions

LinuxServer containers expect host folder ownership to match container `PUID/PGID`.

Get `arrsvc` IDs:

```bash
id arrsvc
```

Set ownership and mode:

```bash
sudo chown -R arrsvc:arrsvc /mnt/content
sudo chmod -R 775 /mnt/content
```

---

## 4) Restrict Port Access

### UFW firewall

Start with strict defaults:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

Allow SSH:

```bash
sudo ufw allow OpenSSH
```

Allow stack services:

```bash
# Jellyfin
sudo ufw allow 18096/tcp
sudo ufw allow 18920/tcp
sudo ufw allow 17359/udp
sudo ufw allow 11900/udp

# Radarr / Sonarr / Prowlarr / Bazarr
sudo ufw allow 17878/tcp
sudo ufw allow 18989/tcp
sudo ufw allow 19696/tcp
sudo ufw allow 16767/tcp

# qBittorrent WebUI + torrent port
sudo ufw allow 18081/tcp
sudo ufw allow 16881/tcp
```

### fail2ban

Install and enable:

```bash
sudo apt -y install fail2ban
sudo systemctl enable --now fail2ban
```

Create SSH jail override:

```bash
sudo nano /etc/fail2ban/jail.d/sshd.local
```

Example:

```ini
[sshd]
enabled = true
maxretry = 5
findtime = 10m
bantime = 1h
ignoreip = 127.0.0.1/8 ::1 192.168.1.100
```

Restart and verify:

```bash
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
```

### CrowdSec

```bash
# If your Ubuntu version is older, you may need a compatible repo build.
curl -s https://packagecloud.io/install/repositories/crowdsec/crowdsec/script.deb.sh | sudo bash
sudo apt -y install crowdsec crowdsec-firewall-bouncer-iptables
sudo systemctl enable --now crowdsec
sudo cscli metrics
```

---

## 5) Install Docker

Switch to `arrsvc`:

```bash
su - arrsvc
```

Install Docker:

```bash
curl -fsSL https://get.docker.com | sh
```

Add `arrsvc` to Docker group:

```bash
sudo usermod -aG docker arrsvc
newgrp docker
```

Check Docker Compose:

```bash
docker compose version

# If not installed:
sudo apt -y install docker-compose-plugin
```

---

## 6) Deploy the Stack with Docker Compose

### Create directory

```bash
mkdir -p /home/arrsvc/arr
cd /home/arrsvc/arr
```

### Create `docker-compose.yml`

```bash
nano /home/arrsvc/arr/docker-compose.yml
```

Paste this config. Then update:

- Time zone
- Jellyfin URL/server hostname
- Gluetun/ProtonVPN values

> [!TIP]
> Confirm `PUID/PGID` values match `id arrsvc`.

```yaml
services:
  jellyfin:
    image: lscr.io/linuxserver/jellyfin:latest
    container_name: jellyfin
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/London
      - JELLYFIN_PublishedServerUrl=https://HOSTNAME_OR_SERVER_IP_HERE:18096
    # if you have an igpu or gpu you can use it for jellyfin encoding
    # devices:
    #   - /dev/dri/renderD128:/dev/dri/renderD128
    #   - /dev/dri/card0:/dev/dri/card0
    # you can find your number by using: getent group render
    # you should get an output like render:x:###
    # replace 993 here with ###
    # group_add:
    #   - "993"
    volumes:
      - /home/arrsvc/arr/jellyfin:/config
      - /mnt/content/series:/data/series
      - /mnt/content/movies:/data/movies
    ports:
      - 18096:8096
      - 18920:8920
      - 17359:7359/udp
      - 11900:1900/udp
    restart: always

  flaresolverr:
    image: ghcr.io/flaresolverr/flaresolverr:latest
    container_name: flaresolverr
    environment:
      - LOG_LEVEL=info
      - TZ=Europe/London
    ports:
      - 18191:8191
    restart: always

  gluetun:
    image: qmcgaw/gluetun:latest
    container_name: gluetun
    cap_add:
      - NET_ADMIN
    devices:
      - /dev/net/tun:/dev/net/tun
    environment:
      - TZ=Europe/London
      - VPN_SERVICE_PROVIDER=protonvpn
      - VPN_TYPE=wireguard
      # Get these from ProtonVPN's WireGuard config generator
      # (account.protonvpn.com -> Downloads -> WireGuard configuration).
      # Use GNU/Linux as platform
      # Uncheck NAT-PMP for compatibility.
      - WIREGUARD_PRIVATE_KEY=YOUR_PRIVATE_KEY_HERE
      - WIREGUARD_ADDRESSES=10.2.0.2/32
      - SERVER_COUNTRIES=SERVER_COUNTRY_HERE
    volumes:
      - /home/arrsvc/arr/gluetun:/gluetun
    ports:
      # qBittorrent ports are published here via gluetun
      - 18081:8080
      - 16881:6881
      - 16881:6881/udp
    restart: always

  radarr:
    image: lscr.io/linuxserver/radarr:latest
    container_name: radarr
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/London
    volumes:
      - /home/arrsvc/arr/radarr/data:/config
      - /mnt/content/movies:/movies
      - /mnt/content/downloads:/downloads
    ports:
      - 17878:7878
    restart: always

  sonarr:
    image: lscr.io/linuxserver/sonarr:latest
    container_name: sonarr
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/London
    volumes:
      - /home/arrsvc/arr/sonarr/data:/config
      - /mnt/content/series:/tv
      - /mnt/content/downloads:/downloads
    ports:
      - 18989:8989
    restart: always

  prowlarr:
    image: lscr.io/linuxserver/prowlarr:latest
    container_name: prowlarr
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/London
    volumes:
      - /home/arrsvc/arr/prowlarr/data:/config
    ports:
      - 19696:9696
    restart: always

  qbittorrent:
    image: lscr.io/linuxserver/qbittorrent:latest
    container_name: qbittorrent
    network_mode: "service:gluetun"
    depends_on:
      - gluetun
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/London
      - WEBUI_PORT=8080
      - TORRENTING_PORT=6881
    volumes:
      - /home/arrsvc/arr/qbit:/config
      - /mnt/content/downloads:/downloads
    restart: always

  seerr:
    image: ghcr.io/seerr-team/seerr:latest
    init: true
    container_name: seerr
    environment:
      - PUID=1000
      - PGID=1000
      - LOG_LEVEL=debug
      - TZ=Europe/London
    ports:
      - 15056:5055
    volumes:
      - /home/arrsvc/arr/seerr:/app/config
    healthcheck:
      test: wget --no-verbose --tries=1 --spider http://localhost:5055/api/v1/settings/public || exit 1
      start_period: 20s
      timeout: 3s
      interval: 15s
      retries: 3
    restart: unless-stopped

  bazarr:
    image: lscr.io/linuxserver/bazarr:latest
    container_name: bazarr
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/London
    volumes:
      - /home/arrsvc/arr/bazarr:/config
      - /mnt/content/movies:/movies
      - /mnt/content/series:/tv
    ports:
      - 16767:6767
    restart: always

  watchtower:
    image: containrrr/watchtower
    container_name: watchtower
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    restart: always
```

### Run stack

From `/home/arrsvc/arr/`:

```bash
docker compose pull
docker compose up -d
```

Check status:

```bash
docker ps
```

If a container fails to start:

```bash
docker logs <CONTAINER_NAME>
```

---

## 7) Configure Apps

### 1. qBittorrent

Get temporary password from logs:

```bash
docker logs -n 200 qbittorrent
```

Open WebUI: `http://SERVER_IP:18081`.

- Log in
- Change password
- Optionally change username

If you get an unauthorized error, use [qBittorrent Unauthorized](#qbittorrent-unauthorized).

> [!NOTE]
> When using gluetun, use `gluetun` as hostname in other apps (not `qbittorrent`).

### 2. Jellyfin

Open: `http://SERVER_IP:18096`

Complete setup:

- Create admin account
- Add libraries:
  - Movies: `/data/movies`
  - Shows: `/data/series`
- Create regular user account

### 3. Radarr and Sonarr

- Radarr: `http://SERVER_IP:17878`
- Sonarr: `http://SERVER_IP:18989`

Setup notes:

- Create login credentials for both
- Go to **Settings -> Download Clients** and add qBittorrent
- Use Docker DNS hostnames (for example, `qbittorrent`) instead of server IP
- Set root folders:
  - Radarr: `/movies`
  - Sonarr: `/tv`

Keep the pages open after setup; you will need API keys later.

### 4. Prowlarr

Open: `http://SERVER_IP:19696`

- Create login credentials
- Add qBittorrent download client
- Connect Sonarr and Radarr:
  - **Settings -> Apps**
  - Hostnames: `sonarr`, `radarr`
  - Keep default ports
  - Paste each app's API key
- Add Flaresolverr in **Settings -> Indexers**
- Add your indexers

### 5. Bazarr

Open: `http://SERVER_IP:16767`

- Connect Sonarr and Radarr:
  - Radarr: host `radarr`, port `7878`, API key
  - Sonarr: host `sonarr`, port `8989`, API key
- Add path mappings:
  - Radarr: `/movies/` -> `/movies/`
  - Sonarr: `/tv/` -> `/tv/`
- Configure subtitle languages and profiles
- Add subtitle providers

### 6. Seerr

Open: `http://SERVER_IP:15056`

If it times out, check logs:

```bash
docker logs -f seerr
```

If needed, see [Seerr permission issues](#seerr-permission-issues).

Setup:

- Connect Jellyfin:
  - URL example: `http://jellyfin:8096`
  - Sync libraries
  - Save settings before continuing
- Connect Radarr and Sonarr:
  - Add URLs + API keys
  - Select quality profiles
- Create user account
  - Optional: enable auto-approve in user permissions

---

## Troubleshooting

### qBittorrent Unauthorized

Stop qBittorrent:

```bash
docker compose down qbittorrent
```

Edit config (example path):

```bash
sudo nano /home/arrsvc/arr/qbit/qBittorrent/qBittorrent.conf
```

In `[Preferences]`, add:

```ini
WebUI\HostHeaderValidation=false
WebUI\CSRFProtection=false
```

Save and restart the container.

### Seerr permission issues

Check Seerr container UID/GID:

```bash
docker run --rm ghcr.io/seerr-team/seerr:latest id
```

Example output: `uid=1000(node) gid=1000(node)`

Set ownership (adjust IDs if needed):

```bash
sudo chown -R 1000:1000 /home/arrsvc/arr/seerr
```

---

## Misc

<details>
  <summary>Ignore this section</summary>

```bash
VM_IP="YOUR_VMS_IP"
PUB_IF="" # Your active interface: ip route show | grep default

sudo sysctl -w net.ipv4.ip_forward=1
echo "net.ipv4.ip_forward=1" | sudo tee /etc/sysctl.d/99-ip-forwarding.conf > /dev/null
sudo sysctl --system

for port in 18096 18920 18191 18081 16881 17878 18989 19696 15056 16767; do
   sudo iptables -t nat -I PREROUTING -i $PUB_IF -p tcp --dport $port -j DNAT --to-destination $VM_IP:$port
done

for port in 17359 11900 16881; do
   sudo iptables -t nat -I PREROUTING -i $PUB_IF -p udp --dport $port -j DNAT --to-destination $VM_IP:$port
done

sudo iptables -I FORWARD -d $VM_IP -m state --state NEW,RELATED,ESTABLISHED -j ACCEPT
sudo iptables -I FORWARD -s $VM_IP -m state --state RELATED,ESTABLISHED -j ACCEPT

sudo iptables -t nat -A POSTROUTING -o $PUB_IF -j MASQUERADE
```
</details>
