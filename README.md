<p align="center">
  <img src="assets/hollow.png" alt="hollow kernel" width="100%">
</p>

<p align="center">
  <strong>v0.2 Ether</strong> &nbsp;·&nbsp; Linux 6.18.69 &nbsp;·&nbsp; Void Linux x86_64-musl
</p>

<p align="center">
  <a href="ether/BUILD.md">Build</a> &nbsp; / &nbsp;
  <a href="ether/reports/PROPOSAL.md">Configuration</a> &nbsp; / &nbsp;
  <a href="ether/reports/HARDWARE.md">First boot</a> &nbsp; / &nbsp;
  <a href="ether/TESTING.md">Benchmarks</a> &nbsp; / &nbsp;
  <a href="CHANGELOG.md">Changelog</a>
</p>

**hollow** is a Linux kernel configuration and build kit for a four-core Intel Skylake desktop with 8 GiB of RAM. Ether booted on a Core i5-6600T with HD Graphics 530, SATA storage, Void musl, runit and bspwm. The stock Void kernel remained the default.

Ether keeps full dynamic preemption and the 1000 Hz timer from [Genesis](https://github.com/ongitsanogu/hollow-kernel/tree/v0.1-genesis). It trims driver families outside the target hardware, bounds CPU and NUMA tables, and signs loadable modules. GCC uses `-Os` except for Maple Tree, where the [stack measurements](ether/reports/frames.tsv) favored `-O2`.

## What changed on the desktop

| Measurement | Genesis | Ether |
| --- | ---: | ---: |
| Boot image | 14.19 MiB | 9.93 MiB |
| Loadable module files | 5,585 | 4,521 |
| Module files with the same compression | 154.60 MiB | 98.69 MiB |
| Reported size of the same 174 loaded modules | 25.60 MiB | 20.91 MiB |
| Total usable RAM | 7,825.05 MiB | 7,831.44 MiB |

The boot image shrank by **30%**. The loaded module total fell by **18.3%**. Most of the larger on-disk reduction came from [changing compression](ether/reports/MODULES.md). The physical RAM readings come from two boots and cannot establish a clean-login saving. [Emulated boot time](ether/reports/BOOT-TIMING.md) increased in both comparison series.

The [first physical diagnostic](ether/reports/HARDWARE.md) recorded 22 passes and one skip. It covered storage, graphics capabilities, networking, the VPN and desktop services. The USB controller was disconnected.

## Inspect the release

Python 3.11+ can check the configuration offline without root access.

```sh
python3 -I ether/scripts/check-config
```

The [25 tuning groups](ether/tuning) are separate commits. The [change ledger](ether/reports/delta.tsv) records 1,332 effective differences and 155 visibility changes. The [full inventory](ether/reports/inventory.tsv) includes unchanged settings.

## Build Ether

Read the [hardware requirements](ether/reports/HARDWARE.md) and [build guide](ether/BUILD.md) first. Use a fresh checkout on Void Linux x86_64-musl, as a regular user.

```sh
./ether/scripts/build --config-only
./ether/scripts/build
./ether/scripts/test-package
./ether/scripts/package
```

The scripts verify upstream Linux, build `6.18.69-hollow-ether` and stage a local XBPS repository. The release contains the recipe, [frozen configuration](ether/configs/ether.config) and measurement tables. Generated keys, packages, machine-specific installers and live boot files stay out of Git.

> [!IMPORTANT]
> Ether is hardware-specific. Review the omitted drivers and check for later security fixes before use. Keep a working kernel and recovery media available. The package contains no initramfs or boot hooks. Bootloader setup and installation require a separate review on the target machine.

For v0.1, see the [Genesis guide](BUILD.md) and [original boot report](FIRST-BOOT.md). The top-level `scripts/` directory contains Genesis tooling and the shared source verifier and resource guard.
