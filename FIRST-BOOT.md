# Genesis on the reference desktop

> This page covers v0.1 Genesis. See the [v0.2 Ether guide](ether/reports/HARDWARE.md) for the new release.

The first manual boot of `6.18.69-hollow` reached bspwm on 20 December 2026. The running configuration matched the reviewed candidate. The original Void kernel was still the default GRUB selection.

| Area | Observation |
| --- | --- |
| Kernel and storage | All 5,585 installed module files matched the local package. The SATA SSD was using AHCI and the ext4 root reported zero errors. |
| Graphics | i915 drove the display. VA-API advertised Intel H.264 encoding and instant replay was active. No sustained frame-rate test was performed. |
| Networking | The USB Wi-Fi adapter connected via rtl8xxxu. The wired e1000e driver bound without a cable. |
| Network protection | Local checks confirmed WireGuard connectivity, IPv4 and IPv6 tunnel routes, the expected VPN exit and nftables drop policies. Tunnel failure and DNS leakage were not tested. |
| Audio and USB | The USB controller exposed HID and audio devices. The session selected its microphone and kept the PC headphones as the playback device. |
| Desktop | bspwm, sxhkd, Polybar, Picom and Dunst were running. |

## Known limitations

- The reference CPU reported [Gather Data Sampling](https://docs.kernel.org/admin-guide/hw-vuln/gather_data_sampling.html) mitigation unavailable on both kernels. The kernel configuration enables the mitigation, but this CPU's microcode lacks the required support.
- The kernel reported [taint flag 8192](https://docs.kernel.org/admin-guide/tainted-kernels.html) after loading an unsigned module. Local file comparisons establish consistency with the build. They do not establish a trusted signature.
- Suspend and resume, Bluetooth, wired traffic and long-duration thermal behavior still need testing.
- The [benchmarks](BENCHMARKS.md) describe short sessions under different loads. Further measurements are needed to evaluate latency, power use and memory consumption.
