# A95X F3 Air Home Server Deployment Guideline (`Armbian Trixie 6.18` + `CUPS` + `Pi-hole` + `Tailscale`)

End-to-end deployment runbook for turning an **A95X F3 Air** (`Shenzhen CYX Industrial Co., Ltd A95XF3-AIR`, Amlogic S905X3, 2 GB RAM, 16 GB eMMC) into a Wi-Fi-only home server running:

- **Armbian Trixie (`6.18.y`)** on internal eMMC (`mmcblk2`)
- **CUPS + `captdriver`** for Canon LBP2900 (`04a9:2676`)
- **Docker Compose** hosting **Pi-hole** and **Tailscale** (Subnet Router + Exit Node)

Cross-references:
- Hardware inventory: [A95XF3_Air_HW_Info.md](A95XF3_Air_HW_Info.md)
- Upstream Ophub reference: [README_OPHUB.md](README_OPHUB.md)
- MT7668 `6.18` Wi-Fi validation report: [OPHUB_ISSUE_3736_REPORT.md](OPHUB_ISSUE_3736_REPORT.md)

> [!IMPORTANT]
> **Critical lesson from `6.12.117` debugging & Issue #3736:**
> 1. Use an Ophub **`6.18.y`** image (`wlan_mt76x8_sdio` is built in; `6.12.117` lacks it).
> 2. Keep the stock `meson-sm1-a95xf3-air.dtb` untouched (do **not** add `no-1-8-v` or cap `max-frequency`).
> 3. Blacklist `btmtksdio` and perform a **cold power cycle** (unplug power for 15+ seconds) before bringing up Wi-Fi. On this combo chip, `btmtksdio` locks the shared SDIO bus and a soft `reboot` does not clear the wedged state.
> 4. **Trade-off:** Bluetooth (`037A:7668` on `mmc0:0001:2`) remains disabled because no working concurrent BT + Wi-Fi configuration exists for this board.

---

## Target Image & Hardware Baseline

| Component | Value |
| --- | --- |
| Release image | `Armbian_26.11.0_amlogic_s905x3_trixie_6.18.63_server_2026.11.14.img.gz` |
| SHA-256 | `9288b183d7046be802cad2af12f60416eb19a7d5a418ba46d2f4982273aad163` |
| DTB (`uEnv.txt`) | `/dtb/amlogic/meson-sm1-a95xf3-air.dtb` |
| `armbian-install` ID | `523` (`A95XF3-Air-100Mb`, `s905x3`, `2GB-Mem,100Mb-Nic,Wifi`, `ext4`) |
| SDIO Wi-Fi / BT | MediaTek MT7668 (`037A:7608` Wi-Fi, `037A:7668` BT) |
| Target printer | Canon LBP2900 (`04a9:2676`) on black USB 2.0 port |

---

## Phase 1: USB Boot, MT7668 Wi-Fi Activation & Network Tuning

### 1.1 Flash USB and set stock DTB

1. Download `Armbian_26.11.0_amlogic_s905x3_trixie_6.18.63_server_2026.11.14.img.gz` from [ophub/amlogic-s9xxx-armbian releases](https://github.com/ophub/amlogic-s9xxx-armbian/releases) and verify its SHA-256 checksum.
2. Flash the image to the USB drive (balenaEtcher, Rufus, or `gzip -dc ... | dd`).
3. Mount the USB `BOOT` partition on your host PC, open `uEnv.txt`, and set:

```ini
FDT=/dtb/amlogic/meson-sm1-a95xf3-air.dtb
```

Do not modify any `.dtb` file. Safely eject the USB drive.

### 1.2 First USB boot (via temporary Ethernet)

1. Plug in **Ethernet (`eth0`)** and the flashed USB drive.
2. Press and hold the hidden **Reset** button inside the 3.5 mm AV jack, plug in power, wait ~5 seconds, then release Reset.
3. Log in over SSH as `root` (rotate the default factory password immediately when prompted).
4. Verify kernel, built-in driver, and firmware availability:

```bash
uname -r
find /lib/modules/$(uname -r) -iname '*76x8*' -o -iname '*7668*'
ls -l /lib/firmware/mediatek/mt7668pr2h.bin
lsmod | grep -E 'btmtk|wlan'
```

Expected: kernel `6.18.63-ophub` (or `6.18.y`), `wlan_mt76x8_sdio.ko*` present, and `/lib/firmware/mediatek/mt7668pr2h.bin` present.

### 1.3 Blacklist `btmtksdio` and cold power cycle

If `btmtksdio` auto-loaded during first boot, it may already have wedged the SDIO chip. Blacklist it cleanly and cut power:

```bash
printf 'blacklist btmtksdio\ninstall btmtksdio /bin/true\n' > /etc/modprobe.d/blacklist-btmtksdio.conf
update-initramfs -u
poweroff
```

Unplug the power cable for **at least 15 seconds**, then reconnect power (keep USB inserted; hold Reset again only if U-Boot has not yet switched default boot order to USB).

### 1.4 Load and persist `wlan_mt76x8_sdio`

After the cold boot:

```bash
lsmod | grep btmtk          # must print nothing
modprobe wlan_mt76x8_sdio
dmesg | grep -Ei 'mmc0|wlan|mt76' | tail -30
ip link | grep wlan
```

Expected:
- `mmc0: new ultra high speed SDR104 SDIO card at address 0001`
- Firmware downloads cleanly and `wlan0` appears in `ip link`.

Persist automatic loading across reboots:

```bash
echo 'wlan_mt76x8_sdio' > /etc/modules-load.d/wlan.conf
```

### 1.5 Connect Wi-Fi, assign Static IP, and disable Power Saving

Replace `<SSID>`, `<PASSWORD>`, `<STATIC_IP_CIDR>`, `<GATEWAY>`, and `<DNS_IP>` with your LAN values (for example `192.168.1.50/24`, `192.168.1.1`).

```bash
nmcli device wifi list ifname wlan0
nmcli dev wifi connect "<SSID>" password "<PASSWORD>" ifname wlan0
```

If your SSID is hidden:

```bash
nmcli dev wifi connect "<SSID>" password "<PASSWORD>" name "<SSID>" hidden yes ifname wlan0
```

Configure static IPv4 and disable NetworkManager Wi-Fi power saving (`powersave = 2`) so the box never drops off Wi-Fi while idle:

```bash
CON_NAME="<SSID>"
nmcli connection modify "$CON_NAME" \
  ipv4.method manual \
  ipv4.addresses "<STATIC_IP_CIDR>" \
  ipv4.gateway "<GATEWAY>" \
  ipv4.dns "<DNS_IP>" \
  802-11-wireless.powersave 2 \
  connection.autoconnect yes

cat <<'EOF' > /etc/NetworkManager/conf.d/default-wifi-powersave-on.conf
[connection]
wifi.powersave = 2
EOF

systemctl restart NetworkManager
```

Verify Wi-Fi link, static IP, powersave state, and USB ports:

```bash
ip -4 addr show wlan0
iw dev wlan0 get power_save     # should report: Power save: off
iw dev wlan0 link
lsusb
```

Unplug `eth0`, run `reboot`, and confirm SSH over `<STATIC_IP>` via `wlan0` succeeds without `eth0` attached.

---

## Phase 2: Install Armbian to Internal eMMC (`mmcblk2`)

> [!NOTE]
> Only proceed to eMMC installation after `wlan0` connects reliably across a reboot from USB.

### 2.1 Optional backup of stock Android eMMC

From the USB-booted Armbian session, back up original eMMC partitions (`mmcblk2`):

```bash
armbian-ddbr
```

Choose `b` (backup). Backups are stored under `/ddbr/backup` on the USB rootfs (ensure sufficient free space or copy the backup off the box).

### 2.2 Install to eMMC with Option `523`

```bash
armbian-install
```

- Select device ID **`523`** (`A95XF3-Air-100Mb`).
- Select filesystem **`ext4`**.

### 2.3 Verify eMMC boot config before unplugging USB

Confirm the eMMC `/boot` and `/etc` carry the required Wi-Fi configuration (mount the eMMC partitions or check if `armbian-install` reports where they are mounted, usually `/mnt/mmcblk2p1` and `/mnt/mmcblk2p2`):

```bash
lsblk -f
```

If still mounted or after mounting temporarily:
- Verify `/boot/uEnv.txt` on eMMC has `FDT=/dtb/amlogic/meson-sm1-a95xf3-air.dtb`.
- Verify `/etc/modprobe.d/blacklist-btmtksdio.conf`, `/etc/modules-load.d/wlan.conf`, and `/etc/NetworkManager/system-connections/` are present on eMMC rootfs.

### 2.4 Power off, remove USB, and verify eMMC boot

```bash
poweroff
```

Unplug the USB boot drive and power on the box. Verify after boot:

```bash
findmnt /
uname -r
lsmod | grep -E 'btmtk|wlan'
ip -4 addr show wlan0
iw dev wlan0 get power_save
lsusb
```

Expected: `/` is mounted on `/dev/mmcblk2p2`, `wlan0` is up with your static IP, `btmtksdio` is absent, and USB hubs/devices enumerate normally.

---

## Phase 3: CUPS Print Server for Canon LBP2900 (`04a9:2676`)

> [!NOTE]
> The commands below outline the target deployment plan; exact `captdriver` build flags and PPD path must be verified against `mounaiban/captdriver` on the live `aarch64` Trixie system during Phase 3 execution.

### 3.1 Install CUPS and build `captdriver` (`aarch64`)

Plug the Canon LBP2900 into the **black USB 2.0 port** and power the printer on. Verify USB detection:

```bash
lsusb | grep 04a9:2676
```

Install CUPS and build toolchain:

```bash
apt update
apt install -y cups cups-client build-essential autoconf automake libtool pkg-config libcups2-dev git
```

Clone and build `mounaiban/captdriver` (inspect its `README` / `INSTALL` first to confirm exact configure/make targets):

```bash
cd /usr/local/src
git clone https://github.com/mounaiban/captdriver.git
cd captdriver
autoreconf -fi
./configure
make -j$(nproc)
make install
```

Locate the installed filter and PPD file (verify paths before registering the printer):

```bash
ls -l /usr/lib/cups/filter/*capt* /usr/local/lib/cups/filter/*capt* 2>/dev/null
find /usr/share/cups /usr/local/share/cups -iname '*LBP2900*' -o -iname '*capt*' 2>/dev/null
```

If `make install` placed the filter under `/usr/local/lib/cups/filter/`, symlink or copy it to `/usr/lib/cups/filter/` so CUPS finds it, then restart CUPS:

```bash
systemctl restart cups
```

### 3.2 Add the printer and enable network sharing

Discover the USB device URI and add the printer:

```bash
lpinfo -v | grep -iE 'usb|canon|capt'
```

Register the printer (replace `<USB_URI>` and `<PPD_PATH>` with the outputs from `lpinfo -v` and `find` above):

```bash
lpadmin -p Canon_LBP2900 -E -v "<USB_URI>" -P "<PPD_PATH>" -o printer-is-shared=true
```

Enable CUPS remote administration, network listening, and printer sharing:

```bash
usermod -aG lpadmin root
cupsctl --remote-admin --remote-any --share-printers
systemctl restart cups
lpstat -p Canon_LBP2900 -l
```

Test printing directly from the server:

```bash
echo "A95X F3 Air CUPS test" | lp -d Canon_LBP2900
```

### 3.3 Auto-enable CUPS queue via `udev` when printer powers on

CUPS pauses USB printers when they are powered off. Create `/etc/udev/rules.d/99-canon-lbp2900.rules`:

```bash
cat <<'EOF' > /etc/udev/rules.d/99-canon-lbp2900.rules
ACTION=="add", SUBSYSTEM=="usb", ATTR{idVendor}=="04a9", ATTR{idProduct}=="2676", RUN+="/usr/sbin/cupsenable Canon_LBP2900"
EOF

udevadm control --reload-rules
```

Test by toggling the printer power switch off and back on, then checking `lpstat -p Canon_LBP2900` reports `idle` and `enabled`.

### 3.4 Client setup (LAN and Tailscale VPN)

Queue URL: `http://<SERVER_IP>:631/printers/Canon_LBP2900` (use LAN IP at home, or Tailscale IP when away).

- **macOS:**
  - *System Settings → Printers & Scanners → Add Printer* → **IP** tab.
  - Address: `<SERVER_IP>:631`, Protocol: **Internet Printing Protocol - IPP**, Queue: `printers/Canon_LBP2900`, Use: **Generic PostScript Printer** (server handles CAPT rasterization via `captdriver`).
  - Alternative: enable Avahi/AirPrint (`avahi-daemon`) on the Armbian host for LAN discovery.
- **Windows:**
  - *Settings → Bluetooth & devices → Printers & scanners → Add device → Add manually*.
  - Choose *Select a shared printer by name* → `http://<SERVER_IP>:631/printers/Canon_LBP2900`.
  - Driver: **Generic → MS Publisher Imagesetter** (sends PostScript to CUPS).
- **Linux:**
  - Either add `ipp://<SERVER_IP>:631/printers/Canon_LBP2900` via CUPS (`lpadmin` or desktop printer GUI with Generic PostScript / IPP Everywhere), or let `cups-browsed` discover shared queues on LAN.

---

## Phase 4: Docker Compose (`Pi-hole` + `Tailscale` Subnet Router & Exit Node)

### 4.1 Create swap and install Docker Engine

With 2 GB RAM (`1.8Gi` usable), configure 1 GB swap before running containers:

```bash
armbian-swap 1
swapon --show
free -h
```

Install Docker Engine and Docker Compose plugin from Docker's official Debian repository:

```bash
apt update
apt install -y ca-certificates curl gnupg
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg
chmod a+r /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" > /etc/apt/sources.list.d/docker.list
apt update
apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

### 4.2 Enable IP forwarding on host (required for Subnet Router & Exit Node)

```bash
cat <<'EOF' > /etc/sysctl.d/99-tailscale-forwarding.conf
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1
EOF
sysctl --system
```

### 4.3 Create `docker-compose.yml`

Check if port `53` or `80` is already bound on the host before starting Pi-hole:

```bash
ss -tulpn | grep -E ':53 |:80 |:631 '
```

If `systemd-resolved` binds `127.0.0.53:53`, disable its stub listener (`DNSStubListener=no` in `/etc/systemd/resolved.conf`, update `/etc/resolv.conf` to point to `127.0.0.1` or router IP, and restart `systemd-resolved`).

Create `/opt/homelab/docker-compose.yml`:

> [!NOTE]
> Pi-hole v6 (`pihole/pihole:latest`) renamed several v5 environment variables (e.g., `WEBPASSWORD` → `FTLCONF_webserver_api_password`, `DNSMASQ_LISTENING` → `FTLCONF_dns_listeningMode`). Verify the pulled image version on startup and adjust env keys if pinning `v5` vs `v6`.

```yaml
services:
  pihole:
    container_name: pihole
    image: pihole/pihole:latest
    network_mode: host
    environment:
      TZ: "Asia/Ho_Chi_Minh"
      FTLCONF_webserver_port: "8080"
      FTLCONF_webserver_api_password: "<PASSWORD>"
      FTLCONF_dns_listeningMode: "all"
      FTLCONF_dns_upstreams: "1.1.1.1;8.8.8.8"
    volumes:
      - ./pihole/etc-pihole:/etc/pihole
      - ./pihole/etc-dnsmasq.d:/etc/dnsmasq.d
    mem_limit: 256m
    restart: unless-stopped

  tailscale:
    container_name: tailscale
    image: tailscale/tailscale:latest
    hostname: a95xf3-server
    network_mode: host
    cap_add:
      - NET_ADMIN
      - SYS_MODULE
    volumes:
      - ./tailscale/state:/var/lib/tailscale
      - /dev/net/tun:/dev/net/tun
    environment:
      TS_AUTHKEY: "<AUTH_KEY>"
      TS_STATE_DIR: "/var/lib/tailscale"
      TS_EXTRA_ARGS: "--advertise-routes=<LAN_SUBNET> --advertise-exit-node --accept-dns=false"
    mem_limit: 128m
    restart: unless-stopped
```

Replace `<PASSWORD>`, `<AUTH_KEY>` (one-off auth key from Tailscale Admin Console), and `<LAN_SUBNET>` (e.g., `192.168.1.0/24`). Both containers use `network_mode: host` so Pi-hole answers LAN + `tailscale0` DNS queries directly and Tailscale handles routing cleanly without Docker NAT overhead.

Start the stack:

```bash
cd /opt/homelab
docker compose up -d
docker compose logs -f --tail=50
```

### 4.4 Post-deploy Tailscale & Pi-hole configuration

1. In the **Tailscale Admin Console**:
   - Approve the advertised **Subnet routes** (`<LAN_SUBNET>`) and **Exit Node** for `a95xf3-server`.
   - Under **DNS → Nameservers**, add the **Tailscale IP** (`100.x.y.z`) of `a95xf3-server` and enable **Override DNS servers** so traveling clients route DNS through Pi-hole.
2. Verify status and memory footprint:

```bash
docker compose ps
docker exec tailscale tailscale status
free -h
```

3. On a remote client connected via Tailscale (with Exit Node enabled), verify:
   - Public IP matches your home ISP.
   - Ad blocking works (`nslookup doubleclick.net` returns `0.0.0.0`).
   - CUPS UI (`http://<LAN_STATIC_IP>:631`) and Canon LBP2900 printing work over the tunnel.
