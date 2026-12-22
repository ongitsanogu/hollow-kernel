# Boot and recovery plan

> This page covers v0.1 Genesis. See the [v0.2 Ether guide](ether/BUILD.md#deployment-boundary) for the new release.

Genesis uses the kernel release `6.18.69-hollow`. Its package places the image under `/boot/hollow/6.18.69-hollow/` and the modules under `/usr/lib/modules/6.18.69-hollow/`. The reference installation used a separate host-generated initramfs and a manually selected GRUB entry.

## Before testing

1. Confirm the original Void kernel, its matching initramfs and its modules are still present. Verify that the original entry is selectable and remains the default.
2. Keep a local keyboard, display, bootable rescue USB and verified backups of the existing boot files and configuration available.
3. Verify the target-specific initramfs, storage drivers, root filesystem and menu entry independently. The dracut image under `work/` is a packaging rehearsal. Keep it out of the boot directory.
4. Select hollow manually for the test boot. Leave the original default unchanged.

## If hollow fails

Return to the GRUB menu and select the known-good Void kernel. On the reference system this was `6.18.69_1`. Once logged in, check `uname -r` and confirm storage and network protection before continuing.

If the menu or original entry is unavailable, use the rescue USB. Identify the correct partitions and inspect the existing boot files read-only before planning any repair. Preserve the original kernel, initramfs and modules. The public build scripts do not install boot entries or perform repairs.
