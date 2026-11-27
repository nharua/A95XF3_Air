# A95XF3-Air Hardware Information

Hardware specification captured from the device running Armbian (`Linux 6.12.117-ophub`). External USB peripherals attached during capture (boot USB flash drive and wireless keyboard receiver) are excluded.

## Device & Platform

| Field | Value |
| --- | --- |
| Model (`/proc/device-tree/model`) | `Shenzhen CYX Industrial Co., Ltd A95XF3-AIR` |
| Device Tree Compatible | `cyx,a95xf3-air`, `amlogic,sm1` |
| Architecture | `aarch64` |

## CPU & Thermal

| Field | Value |
| --- | --- |
| CPU Model | ARM `Cortex-A55` |
| Cores | 4 (`0-3` online) |
| Frequency Range | `1000.0000 MHz` – `2100.0000 MHz` |
| Observed Scaling | `86%` |
| SoC Temperature (`thermal_zone0`) | `60.9°C` |

## Memory

| Field | Value |
| --- | --- |
| Total Usable RAM (`free -h`) | `1.8Gi` |
| Swap | `0B` |

## Internal Storage (eMMC)

| Device | Size | Type | Notes |
| --- | --- | --- | --- |
| `mmcblk2` | `14.6G` | `disk` | Internal eMMC |
| `mmcblk2boot0` | `4M` | `disk` | eMMC boot hardware partition 0 |
| `mmcblk2boot1` | `4M` | `disk` | eMMC boot hardware partition 1 |

## Networking & Wireless

### Ethernet (`eth0`)

| Field | Value |
| --- | --- |
| Interface | `eth0` (`UP`, `BROADCAST,MULTICAST,UP,LOWER_UP`) |
| Observed MAC | `02:00:00:17:21:01` |
| Supported Link Modes (`ethtool`) | `10baseT/Half`, `10baseT/Full` |
| Negotiated Speed / Duplex | `100Mb/s`, `Full` |
| Link Detected | `yes` |

### SDIO Wireless

| Sysfs Device | Vendor ID | Device ID | Notes (inferred from SDIO IDs) |
| --- | --- | --- | --- |
| `/sys/bus/sdio/devices/mmc0:0001:1` | `0x037a` | `0x7608` | MediaTek MT7668 Wi-Fi function |
| `/sys/bus/sdio/devices/mmc0:0001:2` | `0x037a` | `0x7668` | MediaTek MT7668 Bluetooth function |

## USB Host Controllers

| Bus / Device | USB ID | Description |
| --- | --- | --- |
| `Bus 002 Device 001` | `1d6b:0003` | Linux Foundation 3.0 root hub |
| `Bus 001 Device 001` | `1d6b:0002` | Linux Foundation 2.0 root hub |

## Capture Environment

- Kernel / OS: `Linux armbian 6.12.117-ophub #1 SMP PREEMPT_DYNAMIC Fri Nov 13 08:26:34 UTC 2026 aarch64 GNU/Linux`
- Virtual/tunnel interfaces present: `lo`, `sit0@NONE` (`DOWN`), `ip6tnl0@NONE` (`DOWN`)
