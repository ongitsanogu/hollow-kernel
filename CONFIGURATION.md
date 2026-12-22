# Configuration review

> This page covers v0.1 Genesis. See the [v0.2 Ether guide](ether/reports/PROPOSAL.md) for the new release.

The stock file matches both /proc/config.gz and the config embedded in /boot/vmlinuz-6.18.69_1. The original SHA-256 is `9de544e625949ff46cf96153fedfdab30f366da5955ff27baaccf9fe189f5168`. Kbuild resolved [hollow.config](configs/hollow.config) with olddefconfig and reported 6.18.69-hollow. The resolved file hashes to `b2d7ac221046b425780aa24b41699ee918f4cafd1b1970160207b8bba76a319d`.

## Complete symbol delta

| Symbol | Void | hollow | Reason |
|---|---|---|---|
| CONFIG_LOCALVERSION | "_1" | "-hollow" | Separate release and module lookup directory. Automatic VCS suffix remains disabled |
| CONFIG_PREEMPT_VOLUNTARY | y | n | Deselect the previous mutually exclusive default |
| CONFIG_PREEMPT | n | y | Trial full preemption for interactive scheduling under load. Potential costs include extra overhead and reduced throughput |

The [comparison](reports/config-check.txt) checks 10,060 symbols and 88 named capabilities. CONFIG_PREEMPT_DYNAMIC stays enabled so a manual, one-boot `preempt=voluntary` on the hollow entry can isolate this change. No real-time patch, boot parameter edit or forced CPU isolation. Compare the signed source tree's kernel/Kconfig.preempt, kernel/Kconfig.hz and kernel/time/Kconfig.

## Deliberately retained choices

- 1000 Hz matches Void. A 250 Hz periodic tick is 4 ms instead of 1 ms and can reduce active tick overhead. High-resolution timers and scheduler wakeups make those intervals poor estimates of application latency. Compare a separate build if CPU overhead proves measurable.
- NO_HZ_FULL includes idle tick suppression. The stock isolated CPU list was empty. Leave housekeeping, affinities, SMT policy and CPU availability alone on four cores.
- Active intel_pstate with powersave policy, turbo enabled, intel_idle and thermal management already cover this Skylake. No fixed clock or forced performance policy.
- Retain the kernel's performance optimization level, compiler architecture baseline, GCC 14.2.1, no LTO and no native flags. No measured case for overriding GCC or cutting hardware drivers. An unused module on disk has different costs from a loaded driver. Keep BTF and debug information in the build tree. Strip only the staged module debug sections.
- The root disk needs AHCI, sd_mod and ext4 early. Keep modular drivers and validate them inside dracut. A smaller image alone does not prove a faster boot. Keep graphics, networking, Bluetooth and rescue coverage even for disconnected hardware.
- Preserve every mitigation symbol, hardening setting, module signature policy, namespace, cgroup, seccomp and netfilter option. Stock supports signatures without requiring all modules to be signed. Secure Boot was off at audit. Stop if that changes. No changes to firewall, DNS or VPN configuration.

## ZRAM evaluation

No swap was active. A 4 GiB logical LZ4 ZRAM device is a reasonable experiment for browser and desktop bursts on this amount of RAM. The compressed data and metadata consume real memory as pages arrive. Poorly compressible data can increase pressure. LZ4 favors low CPU cost. The existing kernel already provides ZRAM, ZSMALLOC and LZ4. No new kernel feature is needed.

For a separate trial, inspect the Void zramen package and its runit service for support for exactly 4,294,967,296 bytes and lz4. Check no other device manager owns zram0. Select the compressor before setting size, use swap only on the newly allocated RAM device and verify zramctl, /proc/swaps and mm_stat. Keep swappiness at the measured 60 during the first comparison. Do not stack zswap. Measure PSI, real compressed consumption and interactive latency. Avoid disabling active swap under pressure. This is volatile and cannot store a hibernation image across power loss. No swap or service action has been taken. See [Linux ZRAM guidance](https://docs.kernel.org/admin-guide/blockdev/zram.html).

## Intel microcode

The processor is 06-5e-03, platform flags 0x2, running revision 0xf0. The live GDS report reads **Vulnerable: No microcode**. CONFIG_MICROCODE and CONFIG_MITIGATION_GDS are enabled. That message refers to missing mitigation capability even though the CPU already has a microcode revision.

[Void firmware guidance](https://docs.voidlinux.org/config/firmware.html) describes intel-ucode. The local repository pool did not offer it and the expected Intel file was absent. [Intel's release notes](https://github.com/intel/Intel-Linux-Processor-Microcode-Data-Files/blob/main/releasenote.md) list 0xf0 for this Skylake signature. [Reports for the same signature](https://github.com/intel/Intel-Linux-Processor-Microcode-Data-Files/issues/109) also describe GDS. A package install cannot be presumed to resolve it. Verify the exact current package payload, platform mask, revision and support before considering any change. Do not reconfigure the protected Void kernel or overwrite its initramfs.

[Linux GDS documentation](https://docs.kernel.org/admin-guide/hw-vuln/gather_data_sampling.html) describes an AVX-disabling fallback when updated microcode is unavailable. This may affect application compatibility and performance. No command line or firmware change was applied. Review any fallback separately and recheck sysfs on the next test boot.
