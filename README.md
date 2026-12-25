# ✨ Samsung Galaxy Book NT750XDA-KF59U Hackintosh 🌌

<img width="1920" height="1080" alt="Sequoia" src="https://github.com/user-attachments/assets/04f09d71-fb32-479e-920d-c03792b27fdb" />

## 🌿 System Specification
| Name | Description |
| - | - |
| CPU | Intel 11th Gen Tiger Lake Core i5-1135G7 4.20 GHz |
| Chipsets | Intel Tiger Lake-LP |
| Graphics | Intel Iris Xe Graphics G7 |
| Memory | LPDDR4x 4267 MHz 8GB |
| Sound | Realtek HD Audio ALC 256 |
| Wi-Fi / Bluetooth | Intel Wi-Fi 6 AX201 160MHz |
| TouchPad | Samsung I2C Precision TouchPad (SPTP, IOName : ATML3000/ELAN0B00) |
| BIOS | AMI Aptio Setup Utility (Version P21CFD) |

## 🍃 Supported macOS & OpenCore Versions
- macOS Sequoia 15.8.x
- macOS Tahoe 26.7 or newer
- OpenCore r1.0.8

## 🍁 BIOS Settings
- Boot
  - Secure Boot Control : `Off`
  - Fast BIOS Mode : `Off`
- Using RU.efi
  - CpuSetup `(VarStore : 0x2)`
    - CFG Lock `(Variable : 0x43)` : Disabled `(Value : 0x0)`
  - SaSetup `(VarStore : 0x5)`
    - DVMT Pre-Allocated Memory `(Variable : 0x84)` : 64MB `(Value : 0x2)`
    - CD Clock Frequency `(Variable : 0x47)` : 648 MHz `(Value : 0x7)` / 652.8 MHz `(Value : 0x8)`
      - Even though I used RU.efi to force CD Clock Frequency to 648 MHz or higher in BIOS settings, `-igfxcdc` boot arg is still required.

## 📋 Install Guide
- The installation guide is almost the same as the Ice Lake Laptop in the OpenCore Install Guide. [Link](https://dortania.github.io/OpenCore-Install-Guide/config-laptop.plist/icelake.html)
  - However, the following additional settings are required.

1. Apply Fake CPU ID.
    - Cpuid1Data : `E5060700 00000000 00000000 00000000`
    - Cpuid1Mask : `FFFFFFFF 00000000 00000000 00000000`

2. Set `AppleXcpmExtraMsrs` to `True` in Kernel - Quirks of Config.plist.
    - If `AppleXcpmExtraMsrs` in Kernel - Quirks is not set to `True`, the booting stops at the `[EB|#LOG:EXITBS:START]` log.

But, the above settings are already applied to the EFI folder.

> [!IMPORTANT]
> After completing the macOS installation, please refer to the `Installation` section in the [WhateverXe](https://github.com/b00t0x/WhateverXe).

> [!NOTE]
> If you still cannot boot or install macOS, it seems that you need to check the log and modify the settings to suit your Tiger Lake laptop.
> I hope you will solve this yourself.

## ✅ Working
- [X] Intel Iris Xe Graphics QE/CI
- [X] Realtek ALC 256 Internal Speaker
- [X] Realtek ALC 256 Internal Microphone
- [X] Realtek ALC 256 ComboJack Headphone
- [X] Realtek ALC 256 ComboJack Microphone
- [X] Speed Step & Power Management (XCPM)
- [X] Intel Wi-Fi 6 AX201 160MHz
- [X] Intel AX201 Bluetooth
- [X] USB 3.x & USB Port Map
- [X] Integrated Webcam
- [X] Battery Percentage Indication
- [X] Samsung I2C Precision TouchPad (GPIO Interrupt)
- [X] Brightness Control
- [X] Fn Keys (Brightness & Sound Volume Control)
- [X] AirDrop

## ⚠️ Not Tested
- [ ] Sleep & Wake
