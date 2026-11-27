# OPHUB Issue #3736 Report: MT7668 Wi-Fi on A95X F3 Air (`6.18`)

Technical summary of [ophub/amlogic-s9xxx-armbian#3736](https://github.com/ophub/amlogic-s9xxx-armbian/issues/3736) (**"MT7668 Wifi Driver on A95X F3 Air (6.18)"**), cross-referenced with [A95XF3_Air_HW_Info.md](A95XF3_Air_HW_Info.md), [README_OPHUB.md](README_OPHUB.md), and [README_ELSANGITHUB.md](README_ELSANGITHUB.md) for deployment analysis.

## Reported Test Environment (Issue #3736)

| Field | Reported Value |
| --- | --- |
| Upstream issue | `https://github.com/ophub/amlogic-s9xxx-armbian/issues/3736` |
| Device | A95X F3 Air (`S905X3`), `100 Mbps` Ethernet (internal G12A PHY), SDIO Wi-Fi/BT combo (`MT7668RSN`) |
| Armbian image | `Armbian_26.11.0_amlogic_s905x3_trixie_6.18.56_server_2026.10.15.img.gz` (booted from microSD) |
| DTB & configuration | `meson-sm1-a95xf3-air.dtb` (row `523` in `model_database.conf`, marked `BUILD: no`), set via `FDT=` in `uEnv.txt` |

## Key Findings from Issue #3736

### 1. Driver, firmware, and DTB readiness in the `6.18.56` image

- **Built-in kernel module and firmware**: `wlan_mt76x8_sdio` and `/lib/firmware/mediatek/mt7668pr2h.bin` are already included in the Ophub `6.18.56` image.
- **No DTB modifications required**: The stock `meson-sm1-a95xf3-air.dtb` already defines `sdio-pwrseq` (reset GPIO + `ext_clock`) and a `wifi32k` PWM clock (`32768 Hz`).
- **SDIO link enumeration**: The SDIO card enumerates as `mmc0: new UHS-I speed SDR104 SDIO card at address 0001` and operates at `SDR104` speed.

### 2. Wi-Fi behavior with Bluetooth unloaded

When `btmtksdio` is not loaded, `modprobe wlan_mt76x8_sdio` brings up `wlan0`:

- Firmware downloads cleanly.
- Wi-Fi scanning discovers networks.
- Hidden SSID connection works (`nmcli dev wifi connect --ask <ssid> name <ssid> hidden yes`).
- Wi-Fi continues to work across a reboot.

### 3. Shared-chip Wi-Fi / Bluetooth contention (`btmtksdio` vs. `wlan_mt76x8_sdio`)

#### Default auto-load failure

With `btmtksdio` auto-loading by default, Wi-Fi fails on initial probe (`wlan mmc0:0001:1: probe with driver wlan failed with error -1`):

```text
[wlan] nicRxWaitResponse:(RX ERROR) halRxWaitResponse fail!
wlanImageSectionDownloadStage:(INIT ERROR) Firmware download configuration failed!
wlan mmc0:0001:1: probe with driver wlan failed with error -1
```

Simultaneously, the Bluetooth stack logs:

```text
hci0: Invalid bt type 0x80 (spam)
Execution of wmt command timed out
Failed to send wmt patch dwnld (-110)
```

#### Recovery and post-Wi-Fi load order

- **Fix for Wi-Fi**: Blacklisting `btmtksdio` followed by a **cold power cycle** (unplugging power for 10+ seconds) restores Wi-Fi operation.
- **Loading `btmtksdio` after Wi-Fi is already up**: Fails with `hci0: Opcode 0x0c03 failed: -110` (HCI reset timeout); Bluetooth does not initialize in this order either.

### 4. Untested scope in Issue #3736

The reporter explicitly left the following unverified:

- `"Test C"` load order (loading Bluetooth first, then Wi-Fi).
- AP / SoftAP mode.
- Real-world throughput and sustained-load stability.
- Any working Bluetooth configuration alongside Wi-Fi.

## Cross-Reference with Local Target & `elsangithub/mt7668-driver`

| Dimension | Local Capture ([A95XF3_Air_HW_Info.md](A95XF3_Air_HW_Info.md)) | Ophub Issue #3736 (`6.18.56`) | Out-of-tree Patch ([README_ELSANGITHUB.md](README_ELSANGITHUB.md)) |
| --- | --- | --- | --- |
| SoC / DTB | `amlogic,sm1` (`S905X3`), `cyx,a95xf3-air` | `S905X3`, stock `meson-sm1-a95xf3-air.dtb` | Tested on `G12A` (`S905X2`, HG680-FJ / B860H V5) |
| Kernel | `6.12.117-ophub` | `6.18.56` | Validated on `6.12.112-ophub` (no guarantee on `6.18.x`) |
| SDIO IDs | `mmc0:0001:1` (`0x037a:0x7608`), `mmc0:0001:2` (`0x037a:0x7668`) | `MT7668RSN` (`mmc0:0001:1` Wi-Fi) | `037A:7608` / `037A:6602` |
| Wi-Fi module | Not yet verified in capture | Built-in `wlan_mt76x8_sdio` | Out-of-tree DKMS `wlan_mt7668` (`v2.0.2`) |
| Bluetooth handling | `0x7668` present on `mmc0:0001:2` | Must blacklist `btmtksdio` + cold power cycle | Hard-blacklists `btmtksdio` (`install ... /bin/true`) |
| Extra features | — | Stock STA tested only | `ap_mode` (`ap0`), SMP affinity, IRQ (`ffe03000.mmc` on G12A), RPS, FIFO fast-path, `mt7668-shutdown.service` |

## Deployment Analysis Takeaways

1. **In-tree / Ophub-packaged driver may suffice for STA mode**: On `6.18.56`, getting `wlan0` working did not require DTB patches or an out-of-tree DKMS driver — blacklisting `btmtksdio` plus a 10+ second cold power cycle resolved the SDIO probe failure.
2. **Verify local `6.12.117-ophub` contents before deciding**: Check on the local box whether `wlan_mt76x8_sdio` and `/lib/firmware/mediatek/mt7668pr2h.bin` exist in `6.12.117-ophub` (or whether upgrading to an Ophub `6.18.y` build is preferable).
3. **Do not apply `mt7668-dkms` blindly on `6.18.x`**: `elsangithub/mt7668-driver` (`v2.0.2`) was validated on `6.12.112-ophub` (`G12A`/`S905X2`), hardcodes `ffe03000.mmc` IRQ tuning for G12A, and warns against untested kernel trees. Reserve it for cases where built-in `wlan_mt76x8_sdio` is missing, `ap0` (`ap_mode=1`) is needed, or throughput/stability/reboot issues are observed.
4. **Bluetooth remains disabled under both approaches**: Both the Issue #3736 workaround and `mt7668-dkms` disable `btmtksdio` to keep Wi-Fi functional; concurrent BT + Wi-Fi on `A95XF3-Air` remains unverified.
