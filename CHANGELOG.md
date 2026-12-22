# Changelog

## v0.2-ether · 2026-12-22

[Ether](ether/BUILD.md) targets the Intel Skylake desktop and keeps Linux 6.18.69 as its base. The kernel release is `6.18.69-hollow-ether`.

- Applied 25 reversible [configuration groups](ether/reports/PROPOSAL.md) and retained 556 protected selections.
- Kept full dynamic preemption and the 1000 Hz timer. Selected size optimization with a measured Maple Tree exception.
- Added signed Zstandard-compressed modules, an embedded certificate check and a separate local XBPS build.
- Reduced the kernel image from 14.19 to 9.93 MiB. The same 174 loaded modules reported 4.69 MiB less on the reference desktop.
- Recorded [45 guest trials](ether/reports/GUESTS.md) and a [successful physical boot](ether/reports/HARDWARE.md). Emulated startup took longer. Matched desktop idle RAM, real recording performance and suspend testing remain open.

## v0.1-genesis · 2026-12-20

First boot-tested candidate for Void Linux x86_64-musl on Intel Skylake.

- Pinned Linux 6.18.69 and verified its upstream signature and archive checksum.
- Selected full preemption by default and kept runtime switching available.
- Added a distinct kernel release, module tree and nested boot directory.
- Added an unprivileged build, resource limits, a dracut rehearsal and local XBPS packaging.
- Verified 10,060 configuration symbols, 88 required features and 5,585 staged modules.
- Booted the reference desktop alongside the original Void kernel. Recorded [first-boot checks and limitations](FIRST-BOOT.md).

The tag identifies the source and configuration snapshot. Build artifacts and host-specific installation tools are excluded.
