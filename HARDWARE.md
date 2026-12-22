# Reference hardware

> This page covers v0.1 Genesis. See the [v0.2 Ether guide](ether/reports/HARDWARE.md) for the new release.

Genesis was built for a compact Intel Skylake desktop running Void Linux x86_64-musl with runit, X11 and bspwm. Driver support in the configuration extends beyond the devices present during the first boot.

| Component | Reference device | Linux support |
| --- | --- | --- |
| Processor | Core i5-6600T, 4 cores, 4 threads | Intel P-state, idle states, thermal management |
| Memory | 8 GiB | Stock VM policy, optional ZRAM with LZ4 |
| Graphics | Intel HD Graphics 530 | i915, DRM, KMS |
| Storage | SATA SSD, GPT, ext4 | AHCI, SCSI disk, ext4, EFI and VFAT |
| Wireless | TP-Link TL-WN823N, USB `2357:0109` | rtl8xxxu and RTL8192EU firmware |
| Ethernet | Intel I219-LM | Built-in e1000e |
| Audio | Intel HDA and USB microphone | snd_hda_intel, snd_usb_audio |
| USB | DualSense controller, keyboard and storage | HID, hid_playstation, xHCI and USB storage |

The packaging script checks for the firmware file `/usr/lib/firmware/rtlwifi/rtl8192eu_nic.bin.zst` on the build machine. Review that requirement and the [driver checks](scripts/package) before building for another system. See [first boot](FIRST-BOOT.md) for what was actually exercised.
