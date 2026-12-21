# Diskless boot and module results

**45 successful guest boots** across 3 balanced rounds. Each kernel ran the same five scenarios. The runner rotated the order of kernels and reversed the order of scenarios in alternate rounds. Per-boot base results are in [guest-boots.tsv](guest-boots.tsv), one median per boot.

## Minimal boot

QEMU emulator version 11.1.3. Software TCG, one emulator execution thread, four guest CPUs, CPU model max, 512 MiB of guest RAM. No host volumes, network adapters, GPU assignment or passthrough devices. Each minimal boot used the identical compressed ramdisk and a statically linked init program. Its SHA-256 was `c877c997f14e23c69d9f4022a93fb8cda5e666c85670d301de74ffd4e76af364`.

Memory is reported in MiB. Each cell is the median of the per-boot medians, followed by the boot range. The guest sampled memory five times at 200 ms intervals after entering init. Time is the guest boot clock when the test program first ran. It excludes firmware and a desktop session. Emulation time depends on host scheduling.

| Metric | Void | Genesis | Ether |
| --- | ---: | ---: | ---: |
| Time to test init, ms | 3944.84 (3922.84–3963.91) | 3887.55 (3351.20–3971.88) | 5087.93 (4566.78–9416.43) |
| MemTotal | 458.07 (458.07–458.08) | 458.08 (458.08–458.08) | 464.48 (464.48–464.48) |
| MemAvailable | 431.28 (427.00–431.81) | 430.67 (428.79–431.48) | 436.57 (434.56–437.93) |
| Guest size less available | 80.72 (80.19–85.00) | 81.33 (80.52–83.21) | 75.43 (74.07–77.44) |
| MemTotal less available | 26.80 (26.27–31.07) | 27.41 (26.60–29.29) | 27.91 (26.55–29.92) |
| Slab | 9.13 (9.02–9.24) | 9.11 (9.04–9.19) | 8.98 (8.92–9.06) |
| Reclaimable slab | 0.70 (0.68–0.76) | 0.70 (0.68–0.71) | 0.71 (0.70–0.71) |
| Unreclaimable slab | 8.43 (8.34–8.48) | 8.41 (8.35–8.48) | 8.27 (8.21–8.34) |
| Kernel stacks | 1.30 (1.28–1.31) | 1.28 (1.27–1.28) | 1.23 (1.23–1.25) |
| Page tables | 0.34 (0.34–0.34) | 0.34 (0.34–0.34) | 0.34 (0.34–0.35) |
| Per-CPU counters | 1.02 (1.02–1.02) | 1.02 (1.02–1.02) | 1.00 (1.00–1.00) |
| Selected kernel subset | 11.10 (11.00–11.12) | 11.03 (10.99–11.12) | 10.86 (10.80–10.92) |

Ether minus Genesis was **+5.90 MiB available** and **+6.40 MiB reported total**. The selected subset adds unreclaimable slab, kernel stacks, page tables and per-CPU counters. Image reservations can change total usable memory. Neither this subset nor the availability estimate isolates all resident kernel allocations.

The test cannot predict the 8 GiB desktop idle number. Its emulated CPU, firmware, device inventory, software and physical memory size differ. The boot clock cannot establish a faster real login.

## Module checks

| Per boot | Void | Genesis | Ether |
| --- | ---: | ---: | ---: |
| Direct loads with dependencies | 101 | 101 | 101 |
| Kernel taint after direct loads | 0 | 8192 | 0 |
| Rehearsal driver requests | 13 | 13 | 13 |
| Kernel taint after rehearsal | 0 | 8192 | 0 |
| Bubblewrap, seccomp, memfd, eventfd | Pass | Pass | Pass |
| Reported loaded module MiB | 18.64 (18.64–18.64) | 18.64 (18.64–18.64) | 15.13 (15.13–15.13) |
| Post-load available MiB | 379.80 (376.36–381.79) | 378.44 (373.28–380.32) | 393.59 (387.31–393.59) |
| Post-load slab MiB | 19.45 (19.25–19.47) | 19.47 (19.34–19.48) | 19.50 (19.42–19.53) |
| Post-load unreclaimable slab MiB | 18.45 (18.28–18.45) | 18.45 (18.37–18.46) | 18.51 (18.45–18.54) |

The first check exercises module insertion, symbols and signature verification with the drivers for storage, USB, DualSense, audio, i915, networking, filtering and Bluetooth. Built-in e1000e requires no insertion. The second check uses each intact dracut rehearsal plus a temporary test entry point. Its own modprobe resolves and loads the requested drivers from its actual indexes. The runner verifies the driver entries in sysfs. It never runs the normal root pivot.

Post-load readings were taken after releasing all temporary driver copies in the guest ramfs. For every run, the module names and byte count were checked against the loaded guest modules. Real hardware and its dynamic allocations are absent. The miniature guest has no regulatory.db file. Its logged wireless database request is documented in the [hardware review](HARDWARE.md).

The guest also launched Bubblewrap as UID 1000 with isolated user, mount, network, UTS, IPC, cgroup and PID namespaces. Its nested program successfully created memory and event file descriptors and verified an enforced seccomp restriction. This exercises application prerequisites. Discord, desktop portals and actual Flatpak apps need physical session tests.

Genesis reproduced its known unverified-module taint. Stock and Ether remained untainted. The [pressure study](ZRAM.md) checks the same property while loading ZRAM. Physical display, Wi-Fi, audio, suspend/resume, GRUB and the real root filesystem remain untested on Ether.

The emulated CPU reported Speculative Store Bypass exposure on all three builds. The emulated PCI bridge also lacked extended MMCONFIG access. Both findings were present on the reference guests. The physical Genesis system reports the prctl mitigation for Speculative Store Bypass. Check the real CPU again after any future Ether boot. The lab uses etherlab and testswap as userspace parameters, which the guest kernel logs as unrecognized kernel options.

### Loaded driver sizes in the guest

Each row is the median size in KiB reported by the guest’s /proc/modules. The loader confirmed the Live state of each named module. The [per-boot table](guest-modules.tsv) includes all 101 directly loaded modules and dependencies. Additional device allocations and built-in code are outside these counts.

| Module | Void | Genesis | Ether |
| --- | ---: | ---: | ---: |
| i915 | 4716.00 | 4716.00 | 3980.00 |
| ext4 | 1136.00 | 1136.00 | 980.00 |
| ahci | 56.00 | 56.00 | 48.00 |
| rtl8xxxu | 296.00 | 296.00 | 240.00 |
| mac80211 | 1648.00 | 1648.00 | 1436.00 |
| nf_tables | 376.00 | 376.00 | 332.00 |
| wireguard | 120.00 | 120.00 | 96.00 |
| snd_hda_intel | 68.00 | 68.00 | 56.00 |
| snd_usb_audio | 576.00 | 576.00 | 464.00 |
| hid_playstation | 48.00 | 48.00 | 36.00 |

## Later memory window

Two sets of measurements help show changes shortly after initialization. The later five observations start about five guest seconds after the first boot message from the lab or after the module list completed. Each has the same 200 ms spacing as the first window. Memory is in MiB. The table shows the median of per-boot medians and the range across boots. [Both windows](guest-windows.tsv) include every per-boot median in KiB.

| Metric | Void | Genesis | Ether | Ether minus Genesis |
| --- | ---: | ---: | ---: | ---: |
| Base MemTotal | 458.07 (458.07–458.08) | 458.08 (458.08–458.08) | 464.48 (464.48–464.48) | +6.40 |
| Base MemAvailable | 431.36 (430.06–433.40) | 431.48 (430.43–431.79) | 438.02 (436.60–438.60) | +6.54 |
| Base MemTotal less available | 26.72 (24.68–28.01) | 26.60 (26.29–27.64) | 26.46 (25.88–27.88) | -0.13 |
| Base Slab | 9.13 (9.02–9.24) | 9.11 (9.04–9.19) | 8.98 (8.92–9.06) | -0.13 |
| Base Unreclaimable slab | 8.43 (8.34–8.48) | 8.41 (8.35–8.48) | 8.27 (8.21–8.34) | -0.14 |
| Base Selected subset | 11.10 (11.00–11.12) | 11.03 (10.99–11.12) | 10.86 (10.80–10.92) | -0.17 |
| Base VmallocUsed | 4.39 (4.36–4.39) | 4.36 (4.36–4.36) | 4.33 (4.32–4.33) | -0.03 |
| Loaded MemTotal | 458.08 (458.07–458.08) | 458.08 (458.07–458.08) | 464.48 (464.48–464.48) | +6.40 |
| Loaded MemAvailable | 386.84 (383.40–388.80) | 387.20 (383.68–387.38) | 397.84 (393.80–398.29) | +10.64 |
| Loaded MemTotal less available | 71.24 (69.28–74.68) | 70.88 (70.70–74.39) | 66.64 (66.19–70.68) | -4.24 |
| Loaded Slab | 19.45 (19.25–19.47) | 19.47 (19.34–19.48) | 19.50 (19.42–19.53) | +0.03 |
| Loaded Unreclaimable slab | 18.45 (18.28–18.45) | 18.45 (18.37–18.46) | 18.51 (18.45–18.54) | +0.06 |
| Loaded Selected subset | 21.35 (21.16–21.36) | 21.36 (21.27–21.38) | 21.35 (21.26–21.37) | -0.01 |
| Loaded VmallocUsed | 23.67 (23.67–23.68) | 23.67 (23.67–23.68) | 21.52 (21.49–21.54) | -2.15 |

VmallocUsed overlaps other counters. Loaded module sizes are one contribution to memory use. Releasing a module file, freeing initialization code and allocating devices or caches can occur at different times. The guest is short-lived and has no desktop or actual devices.

The [trial manifest](guest-trials.tsv) records the boot image and laboratory ramdisk hashes, initialization clock, taint where measured and post-load samples. NA denotes an inapplicable measurement.
