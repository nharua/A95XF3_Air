# A95X F3 Air home server

Documentation and deployment runbook for converting an A95X F3 Air TV box into a Wi-Fi home server running Armbian Trixie `6.18.y`, CUPS for a Canon LBP2900 printer, Pi-hole, and Tailscale.

## Hardware baseline

Specifications below were captured directly from the target board in [A95XF3_Air_HW_Info.md](A95XF3_Air_HW_Info.md):

| Component | Observed value |
| --- | --- |
| Model | `Shenzhen CYX Industrial Co., Ltd A95XF3-AIR` |
| SoC and DTB compatible | Amlogic S905X3, `cyx,a95xf3-air`, `amlogic,sm1`, `aarch64` |
| CPU | 4x ARM `Cortex-A55`, `1000.0000 MHz` to `2100.0000 MHz` |
| Memory | `1.8Gi` usable RAM |
| Internal eMMC | `14.6G` at `mmcblk2` |
| Ethernet | `eth0`, `100Mb/s` full duplex |
| SDIO Wi-Fi and Bluetooth | MediaTek MT7668, `0x037a:0x7608` on `mmc0:0001:1` and `0x037a:0x7668` on `mmc0:0001:2` |
| USB controllers | USB 3.0 root hub `1d6b:0003` and USB 2.0 root hub `1d6b:0002` |

## Deployment overview

The full installation sequence lives in [A95XF3_Air_DEPLOYMENT_GUIDELINE.md](A95XF3_Air_DEPLOYMENT_GUIDELINE.md) and covers four phases:

1. **USB boot and Wi-Fi setup.** Flash `Armbian_26.11.0_amlogic_s905x3_trixie_6.18.63_server_2026.11.14.img.gz`, set `FDT=/dtb/amlogic/meson-sm1-a95xf3-air.dtb` in `uEnv.txt` without modifying the DTB, blacklist `btmtksdio`, perform a cold power cycle of at least 15 seconds, load `wlan_mt76x8_sdio`, assign a static IPv4 address, and disable Wi-Fi power saving.
2. **Internal eMMC installation.** Back up stock Android partitions with `armbian-ddbr`, install Armbian to `mmcblk2` using `armbian-install` device ID `523` with `ext4`, and verify the Wi-Fi configuration before removing the USB drive.
3. **CUPS print server.** Install CUPS, build `mounaiban/captdriver` on `aarch64` Trixie for the Canon LBP2900 USB printer `04a9:2676`, share the queue over IPP, and add a `udev` rule to re-enable the queue on printer power-on.
4. **Pi-hole and Tailscale stack.** Create 1 GB of swap with `armbian-swap 1`, install Docker Engine and Docker Compose, enable IP forwarding, and deploy Pi-hole v6 and Tailscale as a Subnet Router and Exit Node in `network_mode: host`.

## Known constraints

- **Bluetooth remains disabled.** On the MT7668 combo chip, auto-loading `btmtksdio` wedges the shared SDIO bus and causes `wlan_mt76x8_sdio` probe failure `-1`. Blacklisting `btmtksdio` and cutting power clears the bus for `wlan0`, and concurrent Bluetooth plus Wi-Fi has no verified configuration on this board.
- **Keep the stock DTB and `6.18.y` kernel.** Ophub `6.18.y` images include `wlan_mt76x8_sdio` and `/lib/firmware/mediatek/mt7668pr2h.bin`, and work with the unmodified `meson-sm1-a95xf3-air.dtb`. The out-of-tree `elsangithub/mt7668-driver` DKMS package targets `6.12.112-ophub` on G12A/S905X2 and is reserved as a fallback only.
- **Target deployment steps still require on-device execution.** The CUPS `captdriver` build paths and Pi-hole v6 container environment keys in the guideline need verification on the live `aarch64` Trixie host during deployment.

## Repository contents

| File | Purpose |
| --- | --- |
| [A95XF3_Air_DEPLOYMENT_GUIDELINE.md](A95XF3_Air_DEPLOYMENT_GUIDELINE.md) | End-to-end 4-phase deployment runbook |
| [A95XF3_Air_HW_Info.md](A95XF3_Air_HW_Info.md) | Hardware inventory captured on `6.12.117-ophub` |
| [OPHUB_ISSUE_3736_REPORT.md](OPHUB_ISSUE_3736_REPORT.md) | Technical summary of `ophub/amlogic-s9xxx-armbian#3736` on `6.18.56` |
| [README_OPHUB.md](README_OPHUB.md) | Upstream Ophub Armbian workflow and `model_database.conf` entry `523` reference |
| [README_ELSANGITHUB.md](README_ELSANGITHUB.md) | Upstream `elsangithub/mt7668-driver` `v2.0.2` DKMS reference |
| [AGENTS.md](AGENTS.md) | Repository workflow, language, writing style, and security rules |
| [SESSIONS.md](SESSIONS.md) | Session log and checkpoint history |
