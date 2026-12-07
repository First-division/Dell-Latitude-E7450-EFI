# Dell Latitude E7450 OpenCore EFI

This repository contains an OpenCore-based EFI configuration for running macOS on a Dell Latitude E7450. The project is intended for macOS Monterey and provides the ACPI tables, kexts, drivers, and `config.plist` settings needed to boot and operate macOS on compatible E7450 hardware.

It is an EFI/boot-loader configuration, not a macOS installer or operating-system image. macOS must be installed separately, and support depends on the exact CPU, GPU, Wi-Fi/Bluetooth, SSD, and BIOS configuration of the laptop.

> [!WARNING]
> **Do not keep the SMBIOS serial, MLB, ROM, or UUID values as-is.** The repository contains identifiers in `EFI/OC/config.plist` that should be unique to the installation. Generate new values for the `MacBookPro12,1` SMBIOS before using Apple services or iCloud.

## What is included

- **OpenCore boot loader** in `EFI/BOOT` and `EFI/OC`
- **ACPI patches** for the embedded controller, CPU power management, backlight, HPET, and Windows `_OSI` compatibility
- **Kernel extensions** for SMC emulation, graphics, audio, Ethernet, Wi-Fi, Bluetooth, USB, keyboard/trackpad, battery, and sensors
- **OpenCore resources** for the boot picker, UEFI drivers, tools, and icons
- **OpenCore configuration** in `EFI/OC/config.plist`

The configured SMBIOS model is `MacBookPro12,1`. The graphics configuration targets Intel HD 5500/5600-class Broadwell integrated graphics, as commonly found in the Latitude E7450.

## Repository layout

```text
EFI/
├── BOOT/
│   └── BOOTx64.efi
└── OC/
    ├── ACPI/           # Compiled SSDT tables
    ├── Drivers/        # OpenCore UEFI drivers
    ├── Kexts/          # macOS kernel extensions
    ├── Resources/      # OpenCore picker resources
    ├── Tools/          # OpenShell and other utilities
    ├── OpenCore.efi
    └── config.plist    # Main boot-loader configuration
```

## Main hardware support

The configuration includes support for common E7450 components, including:

- Intel Broadwell CPU power and integrated graphics support
- Intel HD 5500/5600 graphics
- AppleHDA-compatible audio
- Ethernet
- Intel or compatible Wi-Fi and Bluetooth
- USB ports and USB mapping
- Keyboard, trackpad, and brightness controls
- Battery and Dell sensor information

Hardware support is not guaranteed for every E7450 variant. The laptop may use different wireless cards, displays, CPUs, storage devices, or BIOS revisions.

## Installation

1. Back up the existing EFI partition and current boot configuration.
2. Create a macOS recovery or installer USB using a trusted macOS installation guide.
3. Mount the EFI system partition on the E7450 or the installer USB.
4. Copy the repository's `EFI` directory to the root of the EFI partition.
5. Generate unique PlatformInfo values for `MacBookPro12,1`.
6. Validate `EFI/OC/config.plist` with an OpenCore configuration checker or OpenCore's `ocvalidate` utility.
7. Boot the laptop, select the macOS installer or disk in the OpenCore picker, and complete installation.

If the BIOS is already set up for another operating system, enable UEFI boot mode and disable legacy/CSM boot. Secure Boot should be disabled unless it has been configured correctly for this OpenCore setup.

## Maintaining the configuration

- Keep the EFI, kext, and ACPI files together so all paths in `config.plist` remain valid.
- Back up `config.plist` before updates.
- Re-run `ocvalidate` after changing kexts, ACPI tables, or OpenCore settings.
- Review firmware and kext updates for the exact E7450 hardware revision rather than applying an unrelated hackintosh configuration.

## Known limitations

- Apple iMessage, FaceTime, Continuity, AirDrop, and other Apple services require valid, unique PlatformInfo values and are not guaranteed on unsupported Wi-Fi hardware.
- Hardware behavior can vary significantly between E7450 CPUs and peripheral configurations.
- Secure Boot, special BIOS versions, and certain wireless cards may require additional configuration or replacement.
- OpenCore and kext versions should be checked against the macOS version in use; this repository should not be treated as a permanent unverified macOS upgrade path.

## Important notes

Running macOS on non-Apple hardware may violate Apple's software license in your jurisdiction. This project is intended for educational use, hardware restoration, and maintaining a compatible machine. Do not use generated SMBIOS values or Apple services with invalid or duplicated identifiers.
