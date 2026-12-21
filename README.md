<p align="center">
  <img src="assets/hollow.png" alt="hollow kernel" width="100%">
</p>

<p align="center">
  <strong>v0.1 Genesis</strong> &nbsp;·&nbsp; Linux 6.18.69 &nbsp;·&nbsp; Void Linux x86_64-musl
</p>

<p align="center">
  <a href="BUILD.md">Build</a> &nbsp; / &nbsp;
  <a href="CONFIGURATION.md">Configuration</a> &nbsp; / &nbsp;
  <a href="FIRST-BOOT.md">First boot</a> &nbsp; / &nbsp;
  <a href="BENCHMARKS.md">Benchmarks</a> &nbsp; / &nbsp;
  <a href="CHANGELOG.md">Changelog</a>
</p>

**hollow** is a desktop kernel build for Void Linux on Intel Skylake. Genesis explores a single question on a four-core PC with 8 GiB of RAM. Can full kernel preemption keep the desktop responsive when all four cores are busy?

The first build booted into bspwm on an Intel Core i5-6600T with HD Graphics 530. The original Void kernel remained the default boot option. [Early measurements](BENCHMARKS.md) come from different workloads, so the performance question remains open.

## What changed

The build starts with the [Void configuration](configs/void-6.18.69_1.config) and a verified upstream Linux tarball. Of 10,060 configuration symbols, three differ in the [Genesis configuration](configs/hollow.config).

| Kernel setting | Void | hollow |
| --- | --- | --- |
| Release suffix | `_1` | `-hollow` |
| Voluntary preemption by default | On | Off |
| Full preemption by default | Off | On |

Dynamic preemption stays enabled. Both configurations keep the 1000 Hz timer, tickless idle, Intel P-state, the same driver selection and the same security settings. The [configuration check](scripts/check-config) rejects unexpected changes.

## Try the checks

From a checkout, compare the two configurations with Python 3. This step runs offline without root privileges.

```sh
python3 scripts/check-config
```

On Void Linux with XBPS and the [build prerequisites](BUILD.md), run the offline tests to exercise the configuration and package checks against disposable files.

```sh
./scripts/test
```

## Build Genesis

The [build guide](BUILD.md) covers the toolchain, source signature, resource limits and XBPS packaging. The scripts expect a fresh checkout at `~/Projects/hollow-kernel` on Void x86_64-musl. Allow at least 60 GiB of free disk space. The desktop profile uses three jobs at reduced priority.

```sh
cd ~/Projects/hollow-kernel
./scripts/build --config-only
./scripts/build
./scripts/package
```

The result is a local XBPS repository under `dist/`. The build refuses to reuse an installed `6.18.69-hollow` release. It leaves the bootloader and installed kernels alone.

> [!IMPORTANT]
> Genesis is a boot-tested candidate for the [reference hardware](HARDWARE.md). Review the [verification report](VERIFICATION.md), [known limitations](FIRST-BOOT.md) and [recovery plan](RECOVERY.md) before considering a test boot. Installation and boot entries depend on the target machine.

## Source and scope

This repository contains the kernel configurations, build scripts and test reports. [The source verifier](scripts/source) downloads Linux from kernel.org and checks both the pinned SHA-256 and the upstream release signature. The Linux source tree, generated binaries, private signing material and machine-specific installer stay outside Git.
