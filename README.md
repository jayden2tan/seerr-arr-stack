# Seerr *Arr Stack
This is a basic self-hosted arr stack for Jellyfin and Seerr mostly based off of [AmbientNode's](https://ambientnode.uk/self-hosted-media-server-arr-stack-w-jellyfin) guide. 
A majority of this is basically just copied and pasted here, however, there are some slight changes and troubleshooting steps added.

## ARR Stack Setup Guide
> [!NOTE]
> This guide primarily targets a two drive setup. One for the OS and the other to hold the content.
> It is also recommended to set this up on a VM.

### Prerequisites
- Ubuntu Server (recommended Ubuntu 24 LTS or newer)
  - **install OpenSSH during setup**

After setup run the following:

```bash
sudo apt update && sudo apt -y upgrade
sudo apt -y install ca-certificates curl gnupg ufw
sudo reboot
```

---

### Setup Users and SSH Access

> [!WARNING]
> If you mess up in this step you may be locked out from SSHing into your server.

**Setup users**
Create two users:
- ```jump```: SSH entry user
```bash
sudo adduser jump
```
- ```arrsvc```: admin user (sudo, use for docker)
```bash
sudo adduser arrsvc
sudo usermod -aG sudo arrsvc
```

---

**SSH Access**

Setup keys:
```bash
# You will be prompted for input multiple times. 
# You can mostly skip most options by just pressing enter, however, you should still read the prompts.
ssh-keygen -t ed25519 -C "arr-stack"
ssh-copy-id jump@YOUR_SERVER_IP
ssh-copy-id arrsvc@YOUR_SERVER_IP
```

> [!TIP]
> You can find your server ip by using: ```ip a```

Secure SSH server config:
```bash
# Edit /etc/ssh/sshd_config
sudo nano /etc/ssh/sshd_config
```

Set the following values or create them:
```
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
PermitEmptyPasswords no
UsePAM yes
AllowUsers jump arrsvc
```

> [!WARNING]
> By setting ```AllowUsers jump arrsvc``` you will only be able to SSH in to your server with those users.

Restart SSH:
```bash
sudo systemctl restart ssh
```

> [!TIP]
> You might want to confirm you can SSH in to your server while keeping your current session open. You may get locked out otherwise.

### Connect, Format, Mount Second Drive
Identify your disk using:
```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT,MODEL
```
You may see something similar to:
```
NAME          SIZE TYPE FSTYPE MOUNTPOINT   MODEL
sda         465.8G disk                     
sr0          1024M rom                      
nvme0n1     238.5G disk                     
├─nvme0n1p1     1G part vfat   /boot/efi
└─nvme0n1p2 237.4G part ext4   /
```
Remember the name of your *second drive* where the content/media will be stored.
In this case, I will use ```sda``` as an example. You should replace it with the name of *your* drive.

---

**Format**

> [!WARNING]
> **Doing this will ==erase== any data on your drive! Back-up any important data to another location!**
```bash
sudo wipefs -a /dev/sda
sudo parted -s /dev/sda mklabel gpt
sudo parted -s /dev/sda mkpart primary ext4 0% 100%
sudo mkfs.ext4 -L content /dev/sda1
```

---

**Mount**
Create this directory:
```bash
sudo mkdir -p /mnt/content

# Get and copy the UUID of your partition using:
sudo blkid /dev/sda1
```

Add UUID to your fstab (/etc/fstab):
```bash
sudo nano /etc/fstab
```
Add a line like this to your fstab:
```
UUID=YOUR_UUID_HERE  /mnt/content  ext4  defaults,noatime  0  2
```
Mount your drive and verify:
```bash
sudo mount -a
df -h | grep /mnt/content
```

**Folders**
Create the content folders with:
```bash
sudo mkdir -p /mnt/content/{downloads,movies,series}
```

---

### Permissions

LinuxServer containers require host folders to match the specified PUID/PGID so the container user can read and write files properly. We will use the arrsvc user for this as we will use it to run the docker containers later.

Get ```arrsvc``` user ID:
```bash
id arrsvc
```

```bash
sudo chown -R arrsvc:arrsvc /mnt/content
sudo chmod -R 775 /mnt/content
```

---

### Restrict Port Access
**UFW Firewall**
Start by restricting all access:
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

Allow SSH through:
```bash
sudo ufw allow OpenSSH
```

Allow arr stack services:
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

---

**fail2ban**
Install:
```bash
sudo apt -y install fail2ban
sudo systemctl enable --now fail2ban
```
Create a basic override with:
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

Restart services:
```bash
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
```

---

**CrowdSec**
```bash
# You may have to force the script to use a different repository build for an older Ubuntu Server version if your current version doesn't have a dedicated repository build yet.
curl -s https://packagecloud.io/install/repositories/crowdsec/crowdsec/script.deb.sh | sudo bash
sudo apt -y install crowdsec crowdsec-firewall-bouncer-iptables
sudo systemctl enable --now crowdsec
sudo cscli metrics
```

---

### Docker
Switch to ```arrsvc``` user:
```bash
su - arrsvc
```

**Docker Install**
```bash
curl -fsSL https://get.docker.com | sh
```

Add ```arrsvc``` to the docker user group:
```bash
sudo usermod -aG docker arrsvc
newgrp docker
```

Check if docker compose is installed:
```bash
docker compose version

# if not run the following:
sudo apt -y install docker-compose-plugin
```

---

### Deploy Arr Stack with Docker Compose
**Directory Structure**
As ```arrsvc``` still:
```bash
mkdir -p /home/arrsvc/arr
cd /home/arrsvc/arr
```

---

**Docker Compose**
Then create the docker-compose.yml:
```bash
nano /home/arrsvc/arr/docker-compose.yml
```

Paste this into your compose file. You should read the comments for more info on things to change.
Change your timezone and Jellyfin domain. In this guide, we also use gluetun (with protonvpn as it's free) so configure that as well.

> [!TIP]
> You should check to see if the PUID/PGID match with ```id arrsvc```. If they show different numbers you should change them, otherwise you might face permissions issues.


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
      # Uncheck the NAT-PMP option for compatibility.
      - WIREGUARD_PRIVATE_KEY=YOUR_PRIVATE_KEY_HERE
      - WIREGUARD_ADDRESSES=10.2.0.2/32
      - SERVER_COUNTRIES=SERVER_COUNTRY_HERE
    volumes:
      - /home/arrsvc/arr/gluetun:/gluetun
    ports:
      # qbittorrent's ports, now published here instead of on qbittorrent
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

---

**Running Docker**
In the same folder (```/home/arrsvc/arr/```) run:
```bash
docker compose pull
docker compose up -d
```

You can check if everything works running:
```bash
docker ps
```
You should see all your containers and their statuses. If something doesn't start, you should check the logs: 
```bash 
docker logs <NAME_OF_CONTAINER>
```

---

### Configuration

#### 1. qBittorrent (download client)

Open the logs to get the generated temporary password:
```bash
docker logs -n 200 qbittorrent
```

Open the WebUI at ```http://SERVER_IP:18081``` and login. Then, change the password and if you want change the username.
You may encounter an unauthorized error when visiting the webUI. Check the [Troubleshooting](#qbittorrent-unauthorized) section for a solution.

> [!NOTE]
> If you are using with gluetun, you should use gluetun as the DNS name instead of qbittorrent for later steps.

---

#### 2. Jellyfin

Open Jellyfin at ```http://SERVER_IP:18096``` and go through the initial setup:
  - **Create an admin account** to manage your Jellyfin server
  - **Add libraries:** movies with the path ```/data/movies``` and shows at ```/data/series```
  - **Create a normal user account** for regular use

---

#### 3. Radarr and Sonarr

Radarr and Sonarr follow a very similar setup.
Radarr: ```http://SERVER_IP:17878```
Sonarr: ```http://SERVER_IP:18989```

  - **Create a user and password** for both.
  - Go to **Settings -> Download Clients and add qBittorrent.** You can leave the port alone but change the hostname. Since all services are under the same docker network, we can use DNS names instead (ex: qbittorrent instead of your ip)
  - **Set root folders:**
    - Radarr root folder: ```/movies```
    - Sonarr root folder: ```/tv```

Once you're done setting these up, I recommend going to General and keeping these pages open. You will need their API keys later.

---

#### 4. Prowlarr

```http://SERVER_IP:19696```

Start by setting up a user and password.
  - **Add qBittorrent** as a download client. You can follow the same steps as before.
  - **Connect Radarr and Sonarr:**
    - Go to Settings -> Apps and add Sonarr and Radarr
    - You can set the hostname like before (use sonarr and radarr this time) and leave the ports unchanged
    - Paste in your API key for each respective app
  - In **Settings -> Indexers add Flaresolverr**, you may need it to bypass cloudflare protections.
  - **Add indexers.** You can search up indexers online.

---

#### 5. Bazarr

```http://SERVER_IP:16767```

  - **Connect Sonarr and Radarr:**
    - Radarr: host ```radarr```; port ```7878```; add your api key
    - Sonarr: host ```sonarr```; port ```8989```; add your api key
    - Define path mappings for each:
      - Radarr: ```/movies/``` to ```/movies/```
      - Sonarr: ```/tv/``` to ```/tv/```
  - **Set languages:**
    - Go to Languages and add the languages you want for subtitles
    - Create a profile and set defaults separately for movies and shows
  - **Add providers.**

---

#### 6. Seerr

```http://SERVER_IP:15056```

If the connection times out, Seerr may have failed to start and you should check the logs ```docker logs -f seerr```. You can check the [Troubleshooting](#seerr-permission-issues) section if it's a permission issue.

  - **Connect with Jellyfin:**
    - Point Seerr to your Jellyfin url (ex: http://jellyfin:8096)
    - Sync libraries
    - Be sure to save settings then go on to next
  - **Connect Radarr and Sonarr:**
    - Add their URLS and API Keys
    - Select quality profiles
  - **Create user account**
    - In user permissions, you can set auto-approve to enabled so you don't have to manually approve requests.

---

### Troubleshooting

#### qBittorrent Unauthorized
To fix this you have to go into qBittorrent's config file.
Stop the container by running:
```bash
docker compose down qbittorrent
```

Locate the config file. In this guide, it would be at ```/home/arrsvc/arr/qbit/qBittorrent/qBittorrent.conf```.
Edit the file:
```bash
sudo nano /home/arrsvc/arr/qbit/qBittorrent/qBittorrent.conf # replace this with your path
```

Add these two lines in the ```[Preferences]``` section, usually towards the bottom.
```ini
WebUI\HostHeaderValidation=false
WebUI\CSRFProtection=false
```
Save and restart the container.

---
#### Seerr permission issues
If Seerr does not work, it may be due to permission errors.
Find out what uid/gid Seerr is running as:
```bash
docker run --rm ghcr.io/seerr-team/seerr:latest id
```

This will print something like ```uid=1000(node) gid=1000(node)```.
Set the correct permissions (if you get a different uid/gid change it before you run the command):
```bash
sudo chown -R 1000:1000 /home/arrsvc/arr/seerr
```

---

### Misc

<details>
  <summary>Ignore this section</summary>

```bash
VM_IP="YOUR_VMS_IP"
PUB_IF="" # Your active wireless interface: ip route show | grep default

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
