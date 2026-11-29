# Chatreey AN4 (AMD Ryzen 7 8845HS) — Drivers & BIOS

Official driver bundle and BIOS update package for the **Chatreey AN4** mini PC, mirrored
as-is from the official download page:
[ru.chatreey.com/category-uncategorized-ru/an4](https://ru.chatreey.com/category-uncategorized-ru/an4/)

The package contains all drivers for the AN4 (8845HS) for **Windows 10 / Windows 11**,
plus the latest BIOS/EC firmware.

## Specifications

| | |
|---|---|
| Model | AN4 |
| CPU | AMD Ryzen 7 8845HS |
| Memory | 2x DDR5 SO-DIMM, up to 64 GB |
| Graphics | AMD Radeon 780M |
| Storage | 2x M.2 2280 NVMe SSD |
| OS | Windows 11 Pro (drivers support Windows 10/11) |
| Wireless | Wi-Fi 6, Bluetooth 5.2 (Realtek RTL8852BE) |
| Ports | HDMI, USB 3.0, USB 3.2, USB-C 3.2, USB4, RJ45, audio, DC-in |
| Slots | 2x DDR5 SO-DIMM, 2x M.2 2280 |
| Power adapter | 19 V / 6.3 A, 120 W |
| Weight | 0.65 kg |
| Dimensions (W×D×H) | 133 x 127 x 49 mm |

## Repository contents

- `Drivers/` — driver store with 33 packages (AMD chipset, graphics, OpenCL, NPU/XDNA IPU,
  GPIO, PSP, interface and other system drivers)
- `wifi-bt/8852BE_WIFI_Drive/` — Realtek RTL8852BE Wi-Fi driver installer (`setup.exe`)
- `wifi-bt/8852BE_Bluetooth_Drive/` — Realtek RTL8852BE Bluetooth driver (`Install.cmd`,
  includes installation instructions PDF)
- `wifi-bt/Bluetooth Driver_RTL8852BE/` — additional Bluetooth driver package
- `InstallDriver.cmd` — installs **all** drivers from `Drivers/` in one go (see below)
- `unInstallDriver.cmd` — batch uninstaller
- `驱动安装指导.docx` — vendor installation guide (Chinese)
- `bios/` — BIOS + EC firmware update package (`AN4_8845HS_AUTO.zip`, also extracted
  in place for browsing — see below)

## How to install

### All drivers at once

1. Right-click `InstallDriver.cmd` and choose **Run as administrator**
   (the script self-elevates via UAC).
2. It scans every `.inf` under `Drivers\`, installs each one with
   `pnputil /add-driver ... /install`, rescans devices, then **reboots the PC**.

### Individual drivers

- **Wi-Fi:** run `wifi-bt/8852BE_WIFI_Drive/setup.exe`
- **Bluetooth:** run `wifi-bt/8852BE_Bluetooth_Drive/Install.cmd` as administrator
- Any other device: via Device Manager → Update driver → point to the matching
  folder under `Drivers/`

## BIOS update

`bios/AN4_8845HS_AUTO.zip` (from the official site, June 2025) contains the BIOS and
Embedded Controller (EC) firmware update package. The archive is also **extracted in
place** into `bios/` so its contents can be browsed directly on GitHub:

- `bios/8845HS/` — BIOS image `T_BIOS_XinAoDa_PHX_FP7R2_0002.BIN` with AMI flashing tools
  (`AFUWINGUIx64.EXE` / `AFUWINx64.EXE`, run `flash.bat` as administrator)
- `bios/EC/` — Embedded Controller firmware `T_StarRiver7_EC_0004.bin` (in `EC/ROM/`) with
  DOS/EFI/Windows flash tools (in `EC/Tools/`)
- `bios/StarRiver-EC.exe` — standalone EC update utility

Per the vendor, this update *"fixes an error that caused some AN4 systems to not install
properly."*

> **Warning:** flashing the BIOS/EC carries risk — if interrupted, the system may become
> unbootable. Proceed only with a stable power supply, and follow the vendor's video
> guide: [install BIOS.mp4](https://drive.google.com/file/d/1-DDt01nQdPZx_ry4COZhLjb-3KHNUemR/view)
> (also linked on the official product page).

## Cloning this repository

Three graphics/OpenCL binaries exceed GitHub's 100 MB limit and are stored with
**Git LFS**:

- `Drivers/u0403196.inf_amd64_d0c41aa30f8bcfb2/B402774/amdxc64.so`
- `Drivers/amdocl.inf_amd64_ed9912084caba116/amd_comgr.dll`
- `Drivers/amdocl.inf_amd64_ed9912084caba116/amd_comgr_2.dll`

Use a normal clone to get the real files:

```sh
git clone https://github.com/varsoug/AN4-8845HS-drivers.git
```

> Note: GitHub's "Download ZIP" does **not** include LFS content (you would get tiny
> pointer files instead) — clone with [Git LFS](https://git-lfs.com/) installed.

## Source & disclaimer

Drivers were downloaded unmodified from the official vendor page linked above.
All driver files remain the property of their respective owners (AMD, Realtek, etc.);
this mirror is provided for convenience and preservation. If you are a rights holder
and want this repository removed, please open an issue.
