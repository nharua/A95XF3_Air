# OPHUB Armbian deployment reference

Structured reconstruction of the upstream [ophub/amlogic-s9xxx-armbian](https://github.com/ophub/amlogic-s9xxx-armbian) README, scoped for analyzing deployment and maintenance on the `A95XF3-Air` device described in [A95XF3_Air_HW_Info.md](A95XF3_Air_HW_Info.md).

## Upstream overview

OPHUB `amlogic-s9xxx-armbian` builds Debian and Ubuntu based Armbian images for `Amlogic`, `Rockchip`, and `Allwinner` devices. It preserves official Armbian userspace compatibility while adding TV-box device support, eMMC installation scripts, and kernel management tools.

| Resource | Location |
| --- | --- |
| Repository | `https://github.com/ophub/amlogic-s9xxx-armbian` |
| License | `GPL-2.0` |
| Releases | `https://github.com/ophub/amlogic-s9xxx-armbian/releases` |
| Kernel repository | `https://github.com/ophub/kernel` |
| U-Boot repository | `https://github.com/ophub/u-boot` |
| User documentation | `documents/` in the upstream repository |

## Target device entry

The upstream supported-devices table lists `A95X-F3-Air` under the `s905x3` SoC family.

| Field | Upstream value | Source |
| --- | --- | --- |
| SoC | `s905x3` | Supported devices table |
| Listed device | `A95X-F3-Air` | [Issue #2282](https://github.com/ophub/amlogic-s9xxx-armbian/issues/2282) |
| Kernel tag | `stable` | [kernel_stable](https://github.com/ophub/kernel/releases/tag/kernel_stable) |
| eMMC install support | Supported | Only `s905` boxes are limited to `TF/SD/USB` |
| Board database path | `build-armbian/armbian-files/common-files/etc/model_database.conf` | `BOARD` entries in upstream repo |

Local hardware observations in [A95XF3_Air_HW_Info.md](A95XF3_Air_HW_Info.md) report `cyx,a95xf3-air` and `amlogic,sm1` compatible strings, `1.8Gi` usable RAM with `0B` swap, `14.6G` internal eMMC at `mmcblk2`, `100Mb/s` Ethernet on `eth0`, MediaTek MT7668 SDIO Wi-Fi and Bluetooth, and a USB-booted `6.12.117-ophub` kernel.

## Default system access

| System | Default user | Default password | SSH port | IP address |
| --- | --- | --- | --- | --- |
| Armbian OS | `root` | `<PASSWORD>` | `22` | Obtain from router |
| Armbian Docker | `root` | `<PASSWORD>` | `22` | Static MacVLAN IP |

Check the upstream README for the initial factory password and rotate it on first login.

## Backup and eMMC installation workflow

### 1. Boot from external media

For `Amlogic` devices, flash the Armbian `.img` file to a USB drive or TF/SD card using [Rufus](https://rufus.ie/) or [balenaEtcher](https://www.balena.io/etcher/), insert the media into the box, and boot into Armbian.

### 2. Back up original eMMC

Before writing Armbian to internal eMMC, back up the original Android TV partitions from a `TF/SD/USB` boot session.

```shell
armbian-ddbr
```

Enter `b` at the prompt to back up eMMC, or `r` to restore a backup. If eMMC becomes unbootable later, Android TV images for USB-cable flashing are published under [kernel tools releases](https://github.com/ophub/kernel/releases/tag/tools).

### 3. Install Armbian to eMMC

Run the installer from the `TF/SD/USB` Armbian session:

```shell
armbian-install
```

| Flag | Default | Options | Description |
| --- | --- | --- | --- |
| `-m` | `no` | `yes` / `no` | Use mainline u-boot |
| `-a` | `yes` | `yes` / `no` | Use [ampart](https://github.com/7Ji/ampart) to adjust Amlogic eMMC partition tables and DTB partitions |
| `-l` | `no` | `yes` / `no` | Show full device list |

Example command: `armbian-install -m yes -a no`

When `armbian-install` prompts for the target device, select option `523` for this box. Its `model_database.conf` entry specifies the matching 2GB RAM, 100Mb Ethernet, and Wi-Fi variant:

```text
523     :A95XF3-Air-100Mb                              :s905x3   :meson-sm1-a95xf3-air.dtb                 :u-boot-x96maxplus.bin        :NA                                  :NA                              :2GB-Mem,100Mb-Nic,Wifi
```

Observable parameters in option `523` are model `A95XF3-Air-100Mb`, SoC `s905x3`, DTB `meson-sm1-a95xf3-air.dtb`, u-boot `u-boot-x96maxplus.bin`, and hardware profile `2GB-Mem,100Mb-Nic,Wifi`, with the remaining two optional fields set to `NA`.

Reference documentation in the upstream repository includes `documents/` chapter 8 for eMMC installation and section 12.15 in `documents/README.md` for adding or adjusting device definitions.

## On-device management commands

### Update or restore the kernel

Run as `root`, for example after `sudo -i`:

```shell
armbian-update
```

| Flag | Default | Options | Description |
| --- | --- | --- | --- |
| `-r` | `ophub/kernel` | `<owner>/<repo>` | GitHub repository for kernel downloads |
| `-u` | Automation | `stable` / `flippy` / `beta` / `rk3588` / `rk35xx` | Kernel release tag suffix |
| `-k` | Latest version | Kernel version | Exact version such as `5.15.50`, or series such as `5.15` to pull the latest in that series |
| `-b` | `yes` | `yes` / `no` | Back up the currently running kernel before updating |
| `-d` | `deb` | `tar` / `deb` | Preferred package format, falling back to the other if unavailable; `deb` is recommended when compiling drivers |
| `-m` | `no` | `yes` / `no` | Use mainline u-boot |
| `-s` | `none` | `none` / `<DiskName>` | Restore the kernel on eMMC, NVMe, or `sdX` when a system fails to boot |
| `-h` | `none` | `none` | Show help |

Example command: `armbian-update -k 5.15 -u stable -d deb`

Backups live in `/ddbr/backup` and retain the 3 most recent versions. See `documents/` chapter 10 in the upstream repository for recovery details.

### Create swap space

```shell
armbian-swap 1
```

This command creates swap space sized in `GB` with a default of `1`. It helps devices with `1.8Gi` usable RAM run memory-heavy workloads such as Docker.

### Configure APT sources, software, and system settings

- `armbian-apt` switches Debian or Ubuntu software mirrors by country or region.
- `armbian-software` installs, updates, and uninstalls Docker images, desktop tools, and services listed in `build-armbian/armbian-files/common-files/usr/share/ophub/armbian-software/software-list.conf`. Run `armbian-software -u` to refresh the local list. The upstream guide is `documents/armbian_software.md`.
- `armbian-config` opens the interactive Armbian configuration menu.
- `armbian-sync` updates all OPHUB service scripts on the device to the latest version.

### Control front-panel LED display

```shell
armbian-openvfd
```

Debug display behavior using `documents/led_screen_display_control.md` in the upstream repository. Upstream also references [YAopenvfD](https://github.com/7Ji/YAopenvfD) as an alternative openvfd daemon.

### Compile the kernel on-device

```shell
armbian-kernel -u
armbian-kernel -k 6.6.12
```

Upstream instructions live under `compile-kernel/` in the upstream repository.

## Custom image packaging and GitHub Actions

Use this section if deployment requires rebuilding an image with custom partition sizes, filesystem types, kernels, or rootfs overlay files.

### Local packaging with `./rebuild`

1. Clone `https://github.com/ophub/amlogic-s9xxx-armbian` and install dependencies on Ubuntu 24.04:

```shell
sudo apt-get update -y
sudo apt-get full-upgrade -y
sudo apt-get install -y $(cat compile-kernel/tools/script/ubuntu2404-build-armbian-depends)
```

2. Place a base Armbian image under `build/output/images` while keeping the release version and kernel version in the filename, such as `Armbian_21.11.0-trunk_Odroidn2_current_5.15.50.img`.
3. Run `./rebuild` from the repository root. Output images go to `build/output/images`.

| Flag | Default | Description |
| --- | --- | --- |
| `-b` | `all` | Target board codename from `model_database.conf`, underscore-joined list such as `s905x3_s905d`, platform keyword such as `amlogic`, or batch slice |
| `-r` | `ophub/kernel` | GitHub kernel `<owner>/<repo>` |
| `-u` | `stable` | Kernel tag suffix: `stable`, `flippy`, or `beta` |
| `-k` | Default series | Kernel version or series, underscore-joined for multiple builds such as `6.6.12_5.15.50`; applies to `stable`, `flippy`, and `beta` |
| `-a` | `true` | Automatically select the latest kernel in the series specified by `-k` |
| `-t` | `ext4` | ROOTFS filesystem type: `ext4` or `btrfs` |
| `-s` | `512/2560` | Partition sizes in MiB: single value sets ROOTFS, `BOOTFS/ROOTFS` sets both |
| `-n` | None | Builder signature without spaces |

Examples relevant to `s905x3`:

```shell
sudo ./rebuild -b s905x3 -k 6.6.12
sudo ./rebuild -b s905x3 -k 6.1.y
sudo ./rebuild -b s905x3 -k 6.6.12 -s 2560
```

### GitHub Actions workflows

Workflow definitions live under `.github/workflows/` in the upstream repository.

- Fresh build uses `build-armbian-arm64-server-image.yml`, supporting Ubuntu releases such as `resolute` or Debian releases such as `trixie`.
- Repackaging release images uses `build-armbian-using-releases-files.yml`.
- Restructuring official Armbian images uses `build-armbian-using-official-image.yml`.

| Action input | Default | Description |
| --- | --- | --- |
| `armbian_path` | None | Local workflow glob such as `build/output/images/*.img` or download URL |
| `armbian_board` | `all` | Maps to `-b` |
| `kernel_repo` | `ophub/kernel` | Maps to `-r` |
| `kernel_usage` | `stable` | Maps to `-u` |
| `armbian_kernel` | `6.12.y_6.18.y` | Maps to `-k` |
| `auto_kernel` | `true` | Maps to `-a` |
| `armbian_fstype` | `ext4` | Maps to `-t` |
| `armbian_size` | `512/2560` | Maps to `-s` |
| `armbian_files` | `false` | Directory whose contents overlay `build-armbian/armbian-files/common-files`, mirroring the Armbian root directory |
| `builder_name` | None | Maps to `-n` |

Workflow outputs set in environment variables are `PACKAGED_OUTPUTPATH` defaulting to `out`, `PACKAGED_OUTPUTDATE`, and `PACKAGED_STATUS` set to `success` or `failure`.

Docker image build scripts live under `compile-kernel/tools/script/docker` in the upstream repository.

## Omitted upstream sections

To keep context focused on `A95XF3-Air` deployment analysis, this file omits unrelated SoC entries including `a311d`, `s922x`, `s905x4`, `s905x2`, `s905l*`, `s912`, `s905d`, `s905x`, `s905mb`, `s905w`, `s905`, Rockchip `rk*`, and Allwinner `h6*`, as well as contributor acknowledgements and links to `openwrt`, `fnnas`, and `archlinuxarm`.
