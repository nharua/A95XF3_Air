# MediaTek MT7668 SDIO Driver Reference (`elsangithub/mt7668-driver`)

Structured reconstruction of the upstream [elsangithub/mt7668-driver](https://github.com/elsangithub/mt7668-driver) README, scoped for analyzing deployment and integration with [ophub/amlogic-s9xxx-armbian](https://github.com/ophub/amlogic-s9xxx-armbian) on the `A95XF3-Air` device described in [A95XF3_Air_HW_Info.md](A95XF3_Air_HW_Info.md).

## Upstream overview

`elsangithub/mt7668-driver` provides an out-of-tree Linux kernel DKMS driver (`mt7668-dkms`, module `wlan_mt7668`) for the MediaTek MT7668 dual-band 802.11a/b/g/n/ac 2x2 MIMO SDIO combo module. It extends [junglon/mt7668-driver](https://github.com/junglon/mt7668-driver) (originally targeting ZTE B860H V5) with kernel-level SMP thread affinity, dedicated SoftAP mode (`ap0`), UsrMerge firmware path layout, BT driver blacklisting, FIFO interrupt fast-path fixes, and systemd shutdown quiescing.

| Field | Value |
| --- | --- |
| Repository | `https://github.com/elsangithub/mt7668-driver` |
| Documented release | `v2.0.2` (`mt7668-dkms_2.0.2_all.deb`) |
| License | Dual BSD / GPL-2.0 |
| Upstream lineage | `junglon/mt7668-driver` |
| Companion driver (MT7663 / MT7661RSN) | `https://github.com/elsangithub/mt7663-driver` (`mt7663-dkms`) |
| Companion Web UI | `https://github.com/elsangithub/mt7663-router-webui` (`mt7663-router-webui_1.0.1_all.deb`) |

## Upstream tested environment and hardware matrix

Upstream validation was performed on Armbian by Ophub:

- OS / Kernel: Debian 13 (Trixie), `6.12.112-ophub`
- Validated board: FiberHome HG680-FJ (Amlogic S905X2 / Meson G12A)
- Reported baseline metrics: standalone Wi-Fi (`eth0` down), 2.4 GHz and 5 GHz VHT80 up to 867 Mbps PHY, 95.66 Mbps measured download, 3 ms ping, 0.0% packet loss, ~53 °C SoC temperature

| Upstream reference board | Physical module | SDIO IDs (`vendor:device`) | Driver / DTB requirement |
| --- | --- | --- | --- |
| FiberHome HG680-FJ (Variant A) | MediaTek MT7668 | `037A:7608` / `037A:6602` | `mt7668-dkms`, stock DTB |
| FiberHome HG680-FJ (Variant B) | AMPAK MT7661RSN (MT7663) | `037A:7663` / `037A:7603` | `mt7663-dkms` (incompatible with MT7668 driver) |
| ZTE ZXV10 B860H V5 | MediaTek MT7668 | `037A:7608` / `037A:6602` | `mt7668-dkms` + patched DTB (`no-1-8-v;` in `dtb/amlogic/meson-g12a-b860h-v5.dtb`) for warm reboot stability due to Always-On power rails |

Upstream compatibility caveat: DKMS compiles dynamically against installed kernel headers, but compatibility is not guaranteed on untested kernels (mainline vanilla, non-LTS, or newer kernels with breaking `netdev` or `cfg80211` API changes).

Chipset identification command:

```bash
cat /sys/bus/sdio/devices/*/device 2>/dev/null || cat /sys/bus/sdio/devices/*/vendor 2>/dev/null
```

- `0x7608` or `0x6602` (vendor `0x037a`): MediaTek MT7668 (`mt7668-dkms`).
- `0x7663` or `0x7603`: MediaTek MT7663 (`mt7663-dkms`).

## Driver mechanisms and system footprint

Summary of runtime behavior, kernel changes, and host configuration files installed or managed by `mt7668-dkms`:

### Kernel driver modifications

- **FIFO underflow/overflow fast-path (`nic.c`)**: Immediate hardware interrupt clearing for `WASR_RX0/1_UNDER_FLOW` and `WASR_TX1_OVER_FLOW` to prevent chip panic resets under high traffic load.
- **Native SMP thread affinity**: Kernel worker threads (`hif_thread`, `rx_thread`, `main_thread`) are pinned in C via `set_cpus_allowed_ptr` to CPU 1, 2, and 3, keeping CPU 0 unloaded.
- **Thermal calibration**: Radio parameters tuned in the driver/firmware profile for lower SoC operating temperature (~53 °C reported on HG680-FJ).

### System configuration files and services

| Component | Path | Purpose |
| --- | --- | --- |
| DKMS tree | `/var/lib/dkms/mt7668/` | Out-of-tree DKMS source and build artifacts for `wlan_mt7668` |
| Firmware config | `/lib/firmware/wifi.cfg` | Isolated Wi-Fi firmware configuration (UsrMerge-compliant) |
| Stock firmware backup | `/usr/lib/firmware/backup_stock_mt7668/` | Restored on package purge if present |
| Module autoload | `/etc/modules-load.d/wlan_mt7668.conf` | Loads `wlan_mt7668` at boot |
| Module parameters | `/etc/modprobe.d/mt7668.conf` | Configures `options wlan_mt7668 ap_mode=<N>` |
| Bluetooth blacklist | `/etc/modprobe.d/blacklist-mt7668-bluetooth.conf` | Uses `install ... /bin/true` dummy rules to block in-tree `btmtksdio` and avoid SDIO bus lockups |
| Udev performance rules | `/etc/udev/rules.d/99-mt7668-performance.rules` | Triggers IRQ/RPS tuning script on device events |
| IRQ/RPS tuning script | `/usr/lib/udev/mt7668-irq-tune.sh` | Routes SDIO MMC IRQ (`ffe03000.mmc` on G12A) to CPU 2 and 3; sets RPS mask `rps_cpus: e` (CPU 1, 2, 3) |
| Sysctl tuning | `/etc/sysctl.d/99-mt7668-throughput.conf` | Network throughput sysctl parameters |
| Shutdown quiesce service | `/etc/systemd/system/mt7668-shutdown.service` | Quiesces MMC SDIO controller before shutdown/reboot to preserve hardware detection on `sudo reboot` |

### `ap_mode` module parameter

Configured in `/etc/modprobe.d/mt7668.conf`:

| Value | Mode | Interfaces / Behavior |
| --- | --- | --- |
| `ap_mode=0` (default) | Pure Client (STA) | `wlan0` only |
| `ap_mode=1` | Dedicated AP | `ap0` alongside `wlan0` (for SoftAP / hotspot / repeater with `hostapd`) |
| `ap_mode=2` | Dual AP | Two independent virtual AP interfaces |
| `ap_mode=3` | P2P + AP concurrent | Concurrent Wi-Fi Direct and access point operation |

Enable Dedicated AP Mode:

```bash
echo "options wlan_mt7668 ap_mode=1" | sudo tee /etc/modprobe.d/mt7668.conf
sudo reboot
```

## Installation, verification, and purge workflows

### Prerequisites and Ophub header constraint

Do **not** run `apt install linux-headers-$(uname -r)` on Armbian Ophub; Debian/Ubuntu upstream repositories do not carry custom Ophub kernels. Ophub images pre-install headers under `/usr/src/linux-headers-$(uname -r)`.

```bash
sudo apt update
sudo apt install -y dkms build-essential wget
ls -d /usr/src/linux-headers-$(uname -r)
```

### Package installation

```bash
wget https://github.com/elsangithub/mt7668-driver/releases/download/v2.0.2/mt7668-dkms_2.0.2_all.deb
sudo dpkg -i mt7668-dkms_2.0.2_all.deb
sudo reboot
```

### Verification commands

```bash
nmcli device wifi list
sudo nmcli dev wifi connect "<SSID>" password "<PASSWORD>"
sync
iw dev wlan0 link
grep -E "CPU|mmc" /proc/interrupts
```

### Optional companion Web UI (`mt7663-router-webui`)

Provides a Python 3 WSGI web dashboard on port `8080` (`< 25 MB` RAM) for `wlan0` station management, `ap0` SoftAP configuration (WPA2/WPA3, 20/40/80 MHz), and DBDC repeater mode with `iptables` NAT masquerading:

```bash
sudo apt install ./mt7663-router-webui_1.0.1_all.deb
```

### Clean uninstallation (purge)

```bash
sudo apt purge -y mt7668-dkms
```

Purge sequence documented upstream:

1. Brings down `wlan0` (`ip link set dev wlan0 down`).
2. Unloads `wlan_mt7668` (`rmmod wlan_mt7668`).
3. Removes DKMS registration and build artifacts in `/var/lib/dkms/mt7668/`.
4. Deletes `/etc/modules-load.d/wlan_mt7668.conf`.
5. Disables and deletes `/etc/systemd/system/mt7668-shutdown.service`.
6. Removes `/etc/udev/rules.d/99-mt7668-performance.rules`, `/etc/sysctl.d/99-mt7668-throughput.conf`, and `/usr/lib/udev/mt7668-irq-tune.sh`.
7. Restores stock firmware backup from `/usr/lib/firmware/backup_stock_mt7668/` if present.

## Deployment analysis checkpoints for `A95XF3-Air` + `ophub/amlogic-s9xxx-armbian`

Cross-referencing this driver specification with [A95XF3_Air_HW_Info.md](A95XF3_Air_HW_Info.md) and [README_OPHUB.md](README_OPHUB.md) identifies the following items to verify before and during deployment:

1. **SDIO ID match vs. Bluetooth tradeoff**:
   - `A95XF3-Air` exposes `0x037a:0x7608` on `mmc0:0001:1` (MT7668 Wi-Fi) and `0x037a:0x7668` on `mmc0:0001:2` (MT7668 Bluetooth).
   - `blacklist-mt7668-bluetooth.conf` blocks `btmtksdio` via `install ... /bin/true`, which sacrifices SDIO Bluetooth on `mmc0:0001:2` to prevent SDIO bus lockups.
2. **SoC and DTB delta (`G12A / S905X2` -> `SM1 / S905X3`)**:
   - Upstream target was G12A (`S905X2`, kernel `6.12.112-ophub`, FiberHome HG680-FJ / ZTE B860H V5).
   - `A95XF3-Air` is SM1 (`S905X3`, `cyx,a95xf3-air`, `meson-sm1-a95xf3-air.dtb`, `6.12.117-ophub`).
   - Verify whether the SDIO controller IRQ identifier on SM1 matches `ffe03000.mmc` assumed by `/usr/lib/udev/mt7668-irq-tune.sh` (check `/proc/interrupts` on device).
   - Verify whether `meson-sm1-a95xf3-air.dtb` requires any DTB adjustment (analogous to B860H V5 `no-1-8-v;`) or whether `mt7668-shutdown.service` alone preserves warm reboot detection on `A95XF3-Air`.
3. **Ophub kernel and DKMS lifecycle**:
   - Verify DKMS compilation of `mt7668-dkms` `v2.0.2` against `6.12.117-ophub` headers (`/usr/src/linux-headers-6.12.117-ophub`).
   - When running `armbian-update` (`README_OPHUB.md`), `-d deb` is recommended by Ophub for driver compilation; confirm matching headers are installed before rebooting after a kernel update so DKMS autoinstalls `wlan_mt7668` for the new kernel.
4. **Deployment path options with `ophub/amlogic-s9xxx-armbian`**:
   - **On-device installation**: Boot Armbian, back up eMMC (`armbian-ddbr`), install to eMMC (`armbian-install` option `523` for `A95XF3-Air-100Mb`), then install `mt7668-dkms_2.0.2_all.deb` via `dpkg -i`.
   - **Custom image packaging (`./rebuild` or GitHub Actions)**: Cannot rely purely on raw file overlay (`armbian_files`) alone unless DKMS compilation runs inside target chroot/on first boot or pre-built `.ko` + config files are packaged for the exact target kernel (`6.12.y`).
5. **Resource and thermal headroom**:
   - `A95XF3-Air` has `1.8Gi` usable RAM (`0B` swap unless `armbian-swap` is configured) and recorded `60.9°C` at capture time; monitor thermal behavior under sustained Wi-Fi load and confirm `mt7663-router-webui` (`< 25 MB` RAM) if `ap_mode=1` is used.

## Omitted upstream sections

Marketing badges, Bahasa Indonesia localization link (`README.id.md`), promotional throughput/feature wording, and contributor acknowledgements are omitted to keep this reference focused on technical deployment analysis.
