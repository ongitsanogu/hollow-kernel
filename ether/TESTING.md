# Measuring Ether

## Physical protocol

Use the same hardware, applications, services, power profile, monitor settings, audio routing, peripherals and swap configuration on all three releases. Keep a known working kernel and recovery media available. Test connectivity protections before outbound traffic.

1. Rotate the boot order over at least three independent logins per release. Time menu selection to a usable desktop, excluding the menu wait. Record login delays separately.
2. For idle readings, close foreground and tray applications and disable replay. Starting five minutes after bspwm launches, sample once per second for 30 seconds. Record MemTotal and MemAvailable, slab counters, page tables, kernel stacks, CPU time, temperature, module sizes and memory pressure. Preserve caches.
3. Repeat with the same applications and an identical workload. Compare desktop round trips and scheduling delays, including the 95th percentile. Check for audio dropouts during interaction.
4. Test the same recording and replay scene with a connected and disconnected controller. Compare frame timing, playback, audio synchronization and hardware encoding. Test USB, cabled Ethernet, wireless reconnect and a supervised sleep cycle with work saved.
5. Keep unmatched samples separate. Report the median and range across independent boots. Stop testing a release if protection, storage, graphics or input fails.

## Evidence in this release

- [Physical boot](reports/HARDWARE.md) covers the desktop and remaining gaps.
- [Configuration](reports/PROPOSAL.md), [artifact sizes](reports/ARTIFACTS.md) and [module measurements](reports/MODULES.md) separate dependency changes from compression.
- [Guest trials](reports/GUESTS.md) cover 45 diskless boots. [Boot timing](reports/BOOT-TIMING.md) adds nine minimal boots in reversed order and three diagnostic boots. [ZRAM](reports/ZRAM.md) covers 54 pressure trials. These results characterize the emulator and workloads used.
- [Compiler samples](reports/compiler.tsv) and [stack estimates](reports/frames.tsv) document the size profile and its Maple Tree exception.

The public tree includes the configuration and packaging checks plus summarized measurement tables. The original lab filesystem, private host diagnostics and deployment tools stay outside the release.
