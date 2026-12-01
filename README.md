# Redmi Laptop — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-AMD-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-5-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Redmi Laptop** (Laptop, AMD).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Redmi G 2021** | - | - | macOS | [Download 7z](https://github.com/ocboot/Redmi-Laptop-Hackintosh-EFI/releases/download/latest/Redmi-G-2021-EFI.7z) · [Details](https://ocboot.com/redmi-g-2021-efi/) |
| **Xiaomi RedmiBook 13** | - | - | macOS | [Download 7z](https://github.com/ocboot/Redmi-Laptop-Hackintosh-EFI/releases/download/latest/Xiaomi-RedmiBook-13-EFI.7z) · [Details](https://ocboot.com/redmi-redmibook-13-efi/) |
| **Xiaomi RedmiBook 16 Ryzen** | - | - | macOS | [Download 7z](https://github.com/ocboot/Redmi-Laptop-Hackintosh-EFI/releases/download/latest/Xiaomi-RedmiBook-16-Ryzen-EFI.7z) · [Details](https://ocboot.com/redmi-redmibook-16-efi/) |
| **Xiaomi RedmiBook Pro 14S TM2013 Ryzen** | - | - | macOS | [Download 7z](https://github.com/ocboot/Redmi-Laptop-Hackintosh-EFI/releases/download/latest/Xiaomi-RedmiBook-Pro-14S-TM2013-Ryzen-EFI.7z) · [Details](https://ocboot.com/redmi-redmibook-pro-14s-tm2013-efi/) |
| **Xiaomi RedmiBook Pro 15S** | - | - | macOS | [Download 7z](https://github.com/ocboot/Redmi-Laptop-Hackintosh-EFI/releases/download/latest/Xiaomi-RedmiBook-Pro-15S-EFI.7z) · [Details](https://ocboot.com/redmi-redmibook-pro-15s-efi/) |

## Model Notes & BIOS Settings

### Redmi G 2021

Redmi G 2021 gaming laptop (AMD Cezanne platform, Ryzen 7 5800H + RTX 3060) Hackintosh running macOS Ventura 13.6.3.

Notes:

- **Set graphics mode to Switchable/Hybrid in the BIOS**; the RTX 3060 dGPU is unsupported under macOS, so display runs via the AMD iGPU.
- The Type-C port supports HDMI output through a dock/hub.
- Trackpad works, though it may occasionally stop working; microphone is unavailable; no hardware acceleration.

### Xiaomi RedmiBook 13

Xiaomi RedmiBook 13 R (AMD Renoir platform, Ryzen 5 4500U) Hackintosh running macOS Ventura 13.7.1; macOS Ventura 13 is recommended.

iGPU, audio, USB, battery, keyboard, trackpad, brightness control, Bluetooth, CPU power management, and Wi-Fi all work. As usual on AMD platforms, there is no hardware acceleration, which does not affect everyday use.

### Xiaomi RedmiBook 16 Ryzen

Xiaomi RedmiBook 16 Ryzen Edition (AMD Renoir platform, Ryzen 5 4500U) Hackintosh running macOS Ventura 13.6.3.

Key points for this AMD laptop:

- **Bluetooth**: The built-in Realtek Bluetooth works.
- The iGPU lacks hardware acceleration, but 4K playback is effortless and it is plenty capable for office work and development; external display output works.
- Disable Secure Boot in the BIOS (you must set a BIOS password first before disabling it).

### Xiaomi RedmiBook Pro 14S TM2013 Ryzen

Audio (ALC256), Wi-Fi, Bluetooth, and trackpad all work properly; the built-in microphone requires the AMDMicrophone driver.

Notes: The AMD iGPU lacks hardware encode/decode acceleration, though everyday 4K 60fps video playback is smooth.

### Xiaomi RedmiBook Pro 15S

Xiaomi RedmiBook Pro 15S (AMD Cezanne platform, Ryzen 7 5800H) Hackintosh tested on both Sonoma 14.0 and Ventura 13.6.

Notes:

- **macOS Ventura 13 is strongly recommended**: While Sonoma 14 installs, it suffers from random stutter and bugs; AMD iGPU drivers are not 100% mature, so certain system apps may lag when opened.
- iGPU acceleration works (no hardware video decode/encode acceleration); trackpad responsiveness is mediocre, so a mouse is recommended.
- Disabling the XHC1 USB controller is not needed.
- Speakers work; the microphone requires installing AMDMicrophone.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Redmi-Laptop-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
