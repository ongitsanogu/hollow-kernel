# Building v0.2 Ether

Use a fresh checkout on Void Linux x86_64-musl. Run commands from the repository root as an ordinary user. Keep the working directory on a Linux filesystem, separate from any Genesis build. Reserve at least 60 GiB of disk space.

## Inputs

- [Linux 6.18.69](https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.18.69.tar.xz) with SHA-256 `c69bc4aeda5eb41d8b150b2a019b9fdddffb6286c772ff6631a88c1f42c93a04`. The [source helper](../scripts/source) downloads the archive and detached signature. The [verification step](scripts/verify-source) checks the digest and validates the signed tar stream against the pinned stable signer `647F28654894E3BD457199BE38DBBDC86092693E`.
- The [Genesis base](../configs/hollow.config) and [reviewed Ether configuration](configs/ether.config). Ether configuration SHA-256 is `3fe2b67f0727da4f425a2a828b3e92fc79fb457fbf1d67e329be21dbc5f2dd6e`.
- The reference system used GCC 14.2.1, binutils 2.44, GNU Make 4.4.1 and Python 3.14 with Zstandard support. The build needs the Void development toolchain, Bash, Perl, bc, bison, flex, pkg-config, libelf and OpenSSL development files, pahole, rsync, curl, GNU tar, xz, zstd, GnuPG, gpgv, kmod, util-linux, dracut, lsinitrd and native XBPS tools. Check [reference hardware and firmware](reports/HARDWARE.md) before starting.
- The [resource guard](../scripts/guard) requires 2,500 MiB available RAM and 60 GiB free disk at startup. Compilation uses up to three jobs at nice 15 with idle I/O priority. Keep the terminal open.

## Check the configuration

```sh
ether/scripts/check-config
ether/scripts/build --config-only
```

The first check works offline using only the checkout and Python 3.11+. The second acquires any missing upstream inputs, verifies them and extracts into `work/`. It applies the [tuning files](tuning) to Genesis, resolves Kconfig and checks the result byte for byte. A different compiler or dependency can change the result. Investigate any mismatch before continuing.

To audit the effects of each group, use the following optional commands in a clean development checkout. The ledger regenerates the three tracked reports for inspection.

```sh
ether/scripts/configure --steps
ether/scripts/ledger
git diff -- ether/reports
```

## Compile and package

```sh
ether/scripts/build
ether/scripts/test-package
ether/scripts/package
```

The full build checks the source tree against the verified archive. Kbuild writes to `work/ether-build`. The [compiler check](scripts/check-flags) verifies the generic x86-64 target, the normal size profile and the [Maple Tree exception](configs/performance-units). The [image check](scripts/check-image) reads the release, embedded configuration and module certificate from the compressed boot image. Kbuild creates signing material locally. A new key changes artifact hashes. Keep `work/` private.

The test command uses disposable XBPS files and an isolated dry run. The additional signature and image tests need the compiled signing tool and kernel. The packager refuses to reuse an installed Ether release. It stages signed modules, checks dependencies, verifies signatures and checks the 174 [reference modules](reports/baseline-modules.tsv) plus the host's loaded drivers. It compares device alias resolution against the running kernel and checks firmware for Intel graphics and Realtek USB Wi-Fi. A different hardware profile may fail these checks. Review any incompatibility before using the configuration.

The [dracut rehearsal](scripts/initramfs-test) checks early drivers, firmware, dependency closure and basic boot files in a private tree. The XBPS archive includes the versioned kernel, configuration, restricted symbol map and module tree. The rehearsal stays outside the package. Review the local repository under `dist/ether.*` and its `SHA256SUMS`. The XBPS dry run must offer only `hollow-ether-6.18.69_1`.

## Deployment boundary

The machine-specific installer and GRUB helper are excluded. The reference boot used a separately generated initramfs from the installed modules, a dedicated directory under `/boot/hollow/6.18.69-hollow-ether/` and a manually selected GRUB entry. Preserve the original kernel, modules, initramfs, default menu selection and a verified recovery path. Never reuse a release string already installed.

For maintenance, check [upstream releases](https://www.kernel.org/) and the distribution kernel for security fixes. Start with a new branch, fresh build tree, release suffix and package name. Update the source pin, trust checks, config, script assertions and tests together. Recheck every direct and derived change, then repeat the [test protocol](TESTING.md). Local builds do not receive stock kernel updates automatically.
