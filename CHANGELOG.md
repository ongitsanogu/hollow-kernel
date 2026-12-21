# Changelog

## v0.1-genesis · 2026-12-20

First boot-tested candidate for Void Linux x86_64-musl on Intel Skylake.

- Pinned Linux 6.18.69 and verified its upstream signature and archive checksum.
- Selected full preemption by default and kept runtime switching available.
- Added a distinct kernel release, module tree and nested boot directory.
- Added an unprivileged build, resource limits, a dracut rehearsal and local XBPS packaging.
- Verified 10,060 configuration symbols, 88 required features and 5,585 staged modules.
- Booted the reference desktop alongside the original Void kernel. Recorded [first-boot checks and limitations](FIRST-BOOT.md).

The tag identifies the source and configuration snapshot. Build artifacts and host-specific installation tools are excluded.
