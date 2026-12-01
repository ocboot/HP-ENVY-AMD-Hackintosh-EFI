# HP ENVY AMD — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-AMD-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-2-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **HP ENVY AMD** (Laptop, AMD).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **HP ENVY x360 2-in-1 Laptop 15-ey0xxx** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-ENVY-AMD-Hackintosh-EFI/releases/download/latest/HP-ENVY-x360-2-in-1-Laptop-15-ey0xxx-EFI.7z) · [Details](https://ocboot.com/hp-envy-x360-2-in-1-laptop-15-efi/) |
| **HP ENVY x360 Convertible 13-ag0xxx AMD R-3-2300U** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-ENVY-AMD-Hackintosh-EFI/releases/download/latest/HP-ENVY-x360-Convertible-13-ag0xxx-AMD-R-3-2300U-EFI.7z) · [Details](https://ocboot.com/hp-envy-x360-convertible-13-efi/) |

## Model Notes & BIOS Settings

### HP ENVY x360 2-in-1 Laptop 15-ey0xxx

Please update BIOS to the latest version!

Unfortunately, audio does not work: the ALC245 codec produces no speaker output with either AppleALC or VoodooHDA; consider using a USB audio adapter or Bluetooth speakers.

Sometimes it may fail to boot into macOS; simply reboot again (sometimes two reboots are needed to get in).

### HP ENVY x360 Convertible 13-ag0xxx AMD R-3-2300U

Trackpad does not work.

Audio requires VoodooHDA; both speakers and microphone work.

Occasionally it hangs during boot; reboot and try again (sometimes takes multiple attempts).

The SSD is a Lite-On drive; for unknown reasons write speed is slow while read speed is normal (write speed is on par with a SATA SSD).

HDMI external output works.

Webcam works, and battery percentage is displayed, though the reading may not be accurate.

Bluetooth works.

Disable Secure Boot in BIOS.

VoodooHDA installation: extract the package, open the .command installer script inside, and enter your password.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/HP-ENVY-AMD-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
