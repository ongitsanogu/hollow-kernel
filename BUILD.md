# Building hollow

> This page covers v0.1 Genesis. See the [v0.2 Ether guide](ether/BUILD.md) for the new release.

Use a normal account, a Linux filesystem and the dedicated directory `~/Projects/hollow-kernel`. Do not run the build or packaging scripts as root. They never call make install. The source, temporary compiler files, out-of-tree output and staging trees live under work/. Keep those files private. No boot files are used as build destinations.

## Verified inputs

- The current pin is [Linux 6.18.69](https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.18.69.tar.xz) from the [maintained 6.18 line](https://www.kernel.org/releases.html). Its upstream release matches Void's base version. No distribution-specific source patches were applied. The result requires independent testing.
- [Published compressed archive checksum](https://cdn.kernel.org/pub/linux/kernel/v6.x/sha256sums.asc) is `c69bc4aeda5eb41d8b150b2a019b9fdddffb6286c772ff6631a88c1f42c93a04`.
- The [detached signature](https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.18.69.tar.sign) covers the uncompressed tar stream. [Kernel.org's signing guide](https://www.kernel.org/signature.html) identifies Greg Kroah-Hartman by fingerprint `647F28654894E3BD457199BE38DBBDC86092693E`. scripts/source requires both checks and uses a private project keyring. A public key without a usable signing identity failed the first verification. The full key passed. Stop on mismatches.
- GCC 14.2.1, binutils 2.44, make 4.4.1, pahole 1.32, libelf 0.197, dracut 112, kmod 34.2 and Python 3.14 are present. The reference build used the Void packages `base-devel bc bison flex openssl-devel elfutils-devel ncurses-devel pahole rsync xz zstd lz4`. Other prerequisites include Bash, Perl, Python with Zstandard support, curl, GNU tar, GnuPG, coreutils, util-linux, tmux and XBPS. Packaging also checks for the RTL8192EU firmware file, Intel e1000e support and the other reference drivers. Review [the packaging checks](scripts/package) before starting a long build.
- The build sets a fixed builder name, host, timestamp and build number. The configuration and procedure are repeatable. Kbuild may create a fresh private module signing key. Byte-for-byte reproduction is not asserted.

## Commands

From the repository root, use one build method at a time.

```sh
scripts/start
scripts/status
```

This uses a dedicated tmux socket in work/ and can survive closing the terminal. Remain logged in. The pipeline checks the source, compiles and packages without privilege. The log name is in work/current. Exit 0 means all staged checks passed. If there is no status file and the lock is free, the job was interrupted. Review the tail and system headroom before resuming with scripts/start. No concurrent builds share an output tree.

For a foreground build, run the following instead.

```sh
scripts/build --config-only
scripts/build
scripts/package
```

The build verifies the source archive again, reuses its extracted source and incremental objects, resolves olddefconfig and compares every symbol before compilation. Do not edit the extracted source. For independently clean verification, use a fresh work tree after preserving any existing build separately. Never delete a running build or clean the working kernel's modules.

Use `make -j3` via scripts/build, nice 15 and idle I/O priority. scripts/guard samples every two seconds. It requires at least 2500 MiB available RAM and 60 GiB of free project space to start. It interrupts only its own child process group below 1152 MiB available, below 30 GiB disk or at 88 °C package temperature. The initial temperature limit is 85 °C. These conservative guardrails cannot guarantee against sudden OOM or a stalled desktop. If interrupted, preserve logs and objects. Reassess memory and reduce jobs before retrying a memory-related failure.

## Staging and review

scripts/package requires a completed kernel and modules. It checks the image release, embedded config and modules, uses a fresh INSTALL_MOD_PATH, strips staged debug data, removes the build symlink from the payload by moving it outside staging and runs depmod against the staged tree. The Wi-Fi alias, firmware reference, built-in Ethernet and representative module vermagic are checked. The kernel and module files stay versioned. The initramfs rehearsal uses an explicit --kmoddir under work/. It is deliberately excluded from XBPS. Generate a fresh, reviewed host image only after installation approval.

Only an archive with the expected paths, root ownership, modes, hashes, no symlinks and no lifecycle hooks passes. Verify SHA256SUMS in the new dist/genesis.* directory. This is a local repository, with no publication or system repository changes. The package is named hollow-kernel-6.18.69_1 for XBPS version ordering. Its internal kernel release is 6.18.69-hollow. A later XBPS revision alone will not distinguish two builds with the same kernel release. Never overwrite an installed release.

## Security maintenance

Monitor [kernel.org](https://www.kernel.org/) and the [Void kernel template](https://github.com/void-linux/void-packages/blob/master/srcpkgs/linux6.18/template). Before any delayed first installation, check for superseding security fixes. For each update create a review branch and a fresh, versioned workspace. Update the pin, checksum, signature trust decision, release checks, package paths and tests together. Confirm the distribution config and any vendor patches against the new release. Run listnewconfig, olddefconfig and scripts/diffconfig, review every delta and regenerate the allowlist explicitly. Do not carry forward a blind localmodconfig or old private signing key. Test a separately named image, modules and initramfs with the Void fallback intact. Tag only a boot-tested commit. No automatic privileged updates.

## Optional throughput mode

When the machine is otherwise idle, run `~/Projects/hollow-kernel/scripts/throughput` from a normal Kitty shell. It checks the dedicated tmux pane, the active compile phase and available memory. It sends Ctrl+C only to that project's original compile pane and waits for the locks before resuming the incremental build. Objects completed before the interruption are reused. Do not run while another operator manages this same build.

Throughput mode uses four compilation jobs, normal user CPU priority (nice 0) and best-effort I/O priority 0. It does not request a real-time policy, change global scheduler settings or adjust anyone else's processes. Resource guard limits remain active. Packaging stays conservative. The next ordinary scripts/start defaults to the three-job desktop profile. A fresh source verification and dependency walk during a restart are expected.

## Verification utilities

Run scripts/test to exercise the configuration and package safeguards offline. Review [VERIFICATION.md](VERIFICATION.md) for results and limitations.
