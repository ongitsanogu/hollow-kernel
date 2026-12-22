# Genesis build verification

> This page covers v0.1 Genesis. See the [v0.2 Ether guide](ether/reports/HARDWARE.md) for the new release.

**20 December 2026 · build and local packaging passed · first boot passed on the reference PC**

Linux 6.18.69-hollow was built without privileges. Initial compilation used three jobs at nice 15 and idle I/O. The resumed build used four jobs at nice 0 and best-effort I/O priority 0. The final make finished at 20:12:03 CET. The packaging pipeline exited with code 0. The original Void kernel was still running after verification.

| Check | Result |
|---|---|
| Source | [Pinned SHA-256 and GnuPG VALIDSIG](reports/source-verification.txt) passed |
| Configuration | 10,060 symbols checked, 88 required features present, three intended changes. Kbuild labels the generated x86 architecture header comment Linux/x86 instead of Linux/x86_64. CONFIG_X86_64=y remains set |
| Image | x86 bzImage, release 6.18.69-hollow. Extracted config identical to configs/hollow.config |
| Modules | All 5,585 staged modules report 6.18.69-hollow SMP preempt mod_unload. modules.order and modules.builtin match the stock lists byte-for-byte |
| Drivers | depmod produced 5,585 dependency records without diagnostics. The Realtek USB alias covers 2357:0109. The named firmware is installed. Intel e1000e is built in |
| Dracut | Non-host-only rehearsal, 173,637,817 bytes. Matching module tree, init, AHCI, SCSI disk, ext4, USB host, keyboard, i915 and dependency checks. No live image overwritten. This rehearsal is excluded from the package |
| XBPS | 5,602 payload files. Ownership, modes, destinations, hashes, absence of lifecycle scripts and index verified. An isolated dry run selected only hollow-kernel-6.18.69_1 |
| Before installation | Original menu and recovery check passed. /etc/default/grub still matched the private backup. The stock kernel and config hashes were unchanged. No hollow installation or custom.cfg was made |
| Offline tests | [Results](reports/offline-tests.txt) include rejecting a simulated mitigation removal and an unexpected boot path |

## Artifacts

The local XBPS package was 126,698,366 bytes with an installed payload of 677,195,900 bytes before generating a host initramfs. The build directory occupied about 24 GiB. Only the upstream Linux tar stream carries the verified kernel.org signature. The locally built package was unsigned. Build outputs, key material and host diagnostics are excluded from this repository.

## Warning comparison

GCC emitted [nine frame-size warnings](reports/stack-warnings.txt) across six files. One came from lib/maple_tree.c, six from Mellanox mlx5 and two from WireGuard allowedips.c. Each exceeded CONFIG_FRAME_WARN=1024. No warning was hidden, and no driver or threshold was changed. A separate unprivileged Kbuild output directory compiled the same files against the original Void configuration with the same upstream sources and toolchain. All nine locations and sizes matched. This comparison does not prove absence of runtime stack issues or reproduce Void's entire build environment.

The upstream extract-ikconfig helper can report a closed pipe when its decompressor finishes early. The extracted data was compared byte-for-byte for both stock and hollow. The final build and package checks passed.

## Installed system checks

The reference PC booted the separate GRUB entry with the original Void kernel still first. Local checks covered the installed payload, initramfs, module versions and boot configuration. See the [first-boot results](FIRST-BOOT.md) for hardware coverage and known limitations.
