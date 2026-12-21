# Ether configuration proposal

This report covers the Linux 6.18.69 Ether configuration for the Intel desktop. Every difference from Genesis is listed in [delta.tsv](delta.tsv). [inventory.tsv](inventory.tsv) includes the unchanged and disabled options as well as the Void values. The counts describe selections. See the measurements for memory and disk usage.

## Reading the audit

Each group is a separate TOML file and a separate Git commit. Kconfig resolves the groups cumulatively from the same Genesis input. The ledger records the step that changes each derived value, its prompt and source location where available, the intended effect and the cost. A helper shared by multiple drivers can disappear only when its final consumer goes away.

An absent option and a disabled option both contribute no enabled code. The visibility rows track that distinction. A Boolean can select code inside a module, a build policy or a dependency. Counting Boolean selectors does not measure built-in bytes. A module selector is not necessarily one module file.

| Measure | Count |
| --- | ---: |
| Genesis symbols | 10,060 |
| Ether symbols | 8,976 |
| Distinct names inspected | 10,068 |
| Effective value differences | 1,332 |
| Visibility differences only | 155 |
| Protected active selections retained | 556 |

The checks cover mitigation and hardening choices, the display, sound, hardware-monitoring, storage and networking paths, core filesystems, firmware loading, namespaces, cgroups, eBPF and seccomp. The hardware TPM stays enabled. Only the Xen-specific TPM interface and the firmware debug logger leave their respective watched families.

## How the changes resolve

25 independent groups make 400 explicit requests. Kconfig resolves additional differences through dependencies, selections and defaults. Each changed row includes its purpose, expected benefit and compatibility cost.

| Type of change | Count |
| --- | ---: |
| Module selectors removed | 1,026 |
| Built-in or feature selectors removed | 259 |
| Built-in to loadable | 3 |
| Other value or selector changes | 44 |
| Visibility only | 155 |

Local NVMe and its core become loadable because the system boots from AHCI. MII also becomes loadable after its last built-in consumer disappears. The Intel e1000e driver remains built in. Boot storage needs no new driver, and the dracut test retains NVMe as a recovery option.

## Why some vendor features remain

- Keep CPU vendor recognition, machine-check infrastructure, AMD memory encryption support and mitigation selections. CPU_SUP_HYGON selects CPU_SUP_AMD in arch/x86/Kconfig.cpu. In arch/x86/Kconfig, keeping multicore priority scheduling and ACPI with this vendor coverage retains AMD P-state. The legacy Opteron topology probe also remains. ACPI NUMA takes precedence. The current Intel power driver is unchanged.
- Keep the HDMI codec family. Individual Intel, AMD and NVIDIA choices in sound/hda/codecs/hdmi/Kconfig require EXPERT. Enabling it solely for a handful of unloaded modules would expose unrelated choices. The discrete GPUs themselves remain excluded.
- Retain common recovery, hotplug, USB-C and virtual device interfaces as well as uncertain shared dependencies. Some unrelated motherboard and sensor modules remain loadable and take disk space. Test the smaller build before attempting more reductions.

## Groups

### Give Ether a separate kernel release

[00-identity](../tuning/00-identity.toml) · 1 requested setting · 1 effective difference · 0 visibility changes

Resolve a new uname release and module lookup directory. Keep automatic SCM suffixes off.

Isolation only. No memory or performance effect is expected.

**Trade-off.** Ether needs its own matching modules and initramfs. Refuse build or staging collisions.

### Bound the CPU and NUMA tables

[10-topology](../tuning/10-topology.toml) · 2 requested settings · 3 effective differences · 0 visibility changes

Four logical CPUs are present and possible on one NUMA node. Allow eight logical CPUs and two nodes. Keep SMP, CPU hotplug, ACPI NUMA, mempolicy syscalls and CPU frequency management.

Smaller fixed masks, static tables and some objects sized by compile-time limits. Linux already allocates many structures at runtime for possible CPUs.

**Trade-off.** The image cannot use more than eight CPUs or two NUMA nodes. Rebuild before moving to a larger host.

### Remove AMD-only platform drivers from this Intel build

[11-amd-platform](../tuning/11-amd-platform.toml) · 17 requested settings · 27 effective differences · 4 visibility changes

The system has an Intel Skylake CPU, Intel Q170 chipset, Intel VT-d and Intel power controls. Remove AMD platform, AMD IOMMU, AMD-only frequency, KVM SVM and performance counter paths. Keep CPU vendor recognition and every mitigation selector. SCHED_MC_PRIO selects X86_AMD_PSTATE with ACPI and AMD vendor recognition, so keep that driver and only remove its self-test.

Less resident platform code for built-in drivers. Loadable drivers only save disk if absent.

**Trade-off.** Incompatible with an AMD host or AMD-specific platform devices. Keep Intel IOMMU, KVM Intel, Intel P-state, all microcode support and generic ACPI fallback.

### Exclude Xen and Hyper-V guest environments

[12-guest](../tuning/12-guest.toml) · 2 requested settings · 85 effective differences · 10 visibility changes

The machine boots bare metal. Remove Xen-only virtual TPM, Xen guest and Dom0 buses, Xen frontend and backend drivers, Hyper-V guest VMBus and their dependent devices. Keep KVM Intel hosts, KVM guest support, virtio and containers.

Removes always-linked hypervisor support plus unused module files. No claim about startup latency.

**Trade-off.** Do not boot this image on Xen or as a Hyper-V guest. KVM-host Hyper-V enlightenments for guests remain separate.

### Reduce developer-only hot-path checks

[13-diagnostics](../tuning/13-diagnostics.toml) · 6 requested settings · 6 effective differences · 1 visibility change

Skip extra developer assertions on per-CPU accesses, address translation, notifier and scatter-gather bookkeeping. Replace full list debugging with the existing hardened list checks. Retain the ORC unwinder, printk, debugfs, BPF, BTF, ftrace, perf, SLUB debugging support and warnings.

Some resident text and checks on frequently executed paths go away. Validate latency and error reporting on hardware.

**Trade-off.** Less detailed driver bug diagnostics. Reproduce suspect preemption, mapping, list, notifier or DMA faults with Genesis. Reject any change to LIST_HARDENED.

### Limit the global debug and data symbol catalogues

[14-debug-catalog](../tuning/14-debug-catalog.toml) · 2 requested settings · 3 effective differences · 3 visibility changes

Keep function symbols and stack traces. Remove automatic registration of every dynamic pr_debug site. Keep the dynamic debug core for explicitly opted-in modules. The reference kernel has no livepatch enabled.

Reduces resident symbol names, format strings, debug tables and associated code. Keep BTF for BPF-based tooling.

**Trade-off.** No dynamic firmware filename and checksum logging, fewer runtime debug messages and no general data-symbol lookup in kallsyms. Keep the private System.map and unstripped vmlinux for offline analysis.

### Limit GPU drivers to the reference display stack and recovery paths

[20-graphics](../tuning/20-graphics.toml) · 7 requested settings · 43 effective differences · 5 visibility changes

Keep i915, its media, HDMI, display and memory helpers, simpledrm, EFI framebuffers, virtual GPU support and USB displays. Omit discrete AMD, NVIDIA, newer Intel Xe and old server display controllers.

Mainly module and firmware-selection savings. Omission of an unloaded GPU driver cannot free its nominal size from idle RAM.

**Trade-off.** No acceleration on the removed GPUs, including after a hardware transplant. Preserve every i915 selector, DRM render support and the fallback console.

### Omit unrelated PCI audio cards and FireWire audio

[21-legacy-audio](../tuning/21-legacy-audio.toml) · 65 requested settings · 82 effective differences · 8 visibility changes

The desktop uses Intel HDA, Realtek ALC221 in the ALC269 family, HDMI and USB audio. Preserve the complete Intel HDA, Intel SoC, standard USB and MIDI paths.

Module files only for drivers that never loaded.

**Trade-off.** Old discrete PCI sound hardware and IEEE 1394 audio interfaces will need a different build.

### Drop AMD audio coprocessors

[22-amd-audio](../tuning/22-amd-audio.toml) · 14 requested settings · 40 effective differences · 6 visibility changes

The onboard audio controller and display engine are Intel. Keep AVS, SOF Intel, HDA generic and HDMI Intel. The DualSense uses USB audio independently.

Fewer modules and AMD machine-driver dependencies on disk.

**Trade-off.** No AMD ACP support. Leave the HDMI codec group intact because individual choices require EXPERT.

### Keep cameras and video interfaces while filtering broadcast devices

[23-media](../tuning/23-media.toml) · 7 requested settings · 344 effective differences · 17 visibility changes

Select the upstream media filter for cameras. Retain V4L2, media controller, USB UVC, GSPCA webcams, HDMI CEC and GPU media support. Omit analogue and digital TV, SDR, radio, test and embedded media platforms.

Drops unused tuners and receiver modules from disk. GPU Screen Recorder uses DRM and VA-API independently.

**Trade-off.** Some TV, tuner, radio and non-UVC capture devices require the unfiltered config. Verify USB camera modules remain.

### Omit storage fabrics and remote storage targets

[30-fabrics](../tuning/30-fabrics.toml) · 23 requested settings · 54 effective differences · 9 visibility changes

AHCI and local SCSI disks use neither network storage targets nor Fibre Channel. Keep normal SATA, SCSI disk, USB mass storage, UAS, virtual disks, RAID, device mapper and SMB/NFS clients.

Mostly fewer modules. Remove the iSCSI boot table probe from the built-in path.

**Trade-off.** No iSCSI or NVMe over Fabrics boot, Fibre Channel adapters, storage targets or vhost SCSI target. TCP/IP and local NVMe are separate.

### Remove discrete RAID, SAS and parallel SCSI adapter drivers

[31-enterprise-scsi](../tuning/31-enterprise-scsi.toml) · 41 requested settings · 57 effective differences · 9 visibility changes

Only Intel AHCI is present. Keep SCSI core, sd, sg, sr, virtio-scsi, USB and the libata transport. Disable individual adapters while preserving SCSI_LOWLEVEL and SCSI.

Avoid a large set of unused controller modules. They are normally absent from RAM.

**Trade-off.** Unsupported RAID, parallel SCSI or SAS controllers need the original kernel during recovery. Software MD and device mapper remain available.

### Drop discrete parallel ATA and obsolete SATA adapters

[32-legacy-ata](../tuning/32-legacy-ata.toml) · 52 requested settings · 63 effective differences · 7 visibility changes

AHCI is bound to the Q170 controller. Keep AHCI, ATA_PIIX, ATA_GENERIC, ACPI, DMA, Intel SATA, USB storage and the generic SFF layer for fallback.

Retires unused modules and their adapter-specific probes when present.

**Trade-off.** No boot from the listed legacy add-in IDE or SATA cards. USB bridges use the USB storage or UAS stacks.

### Move local NVMe to loadable modules

[33-nvme](../tuning/33-nvme.toml) · 1 requested setting · 2 effective differences · 0 visibility changes

Boot storage is SATA. Keep the PCI NVMe driver and core available on demand. Retain support for external mass storage.

Moves an unused block driver and supporting core out of the permanent kernel image. Gains depend on whether the module is loaded at runtime.

**Trade-off.** A future NVMe root would require an initramfs carrying nvme and nvme_core. Retain both in the recovery rehearsal.

### Leave cluster and obsolete volume formats out of this desktop

[34-filesystems](../tuning/34-filesystems.toml) · 12 requested settings · 19 effective differences · 8 visibility changes

Keep ext2/3 through ext4, Btrfs, XFS, JFS, F2FS, FAT, exFAT, NTFS, HFS+, EROFS, ISO, UDF, squashfs, FUSE, overlayfs, NFS, CIFS, tmpfs and the recovery paths. No distributed volume or cluster manager was detected.

Unloaded filesystem modules and their private dependencies consume disk only. Shared filesystem helpers stay if selected.

**Trade-off.** Access to the omitted cluster, Ceph and legacy formats requires the fallback kernel. No change to the active filesystem or its mount options.

### Exclude RDMA hardware families and transports

[40-rdma](../tuning/40-rdma.toml) · 2 requested settings · 40 effective differences · 8 visibility changes

The built-in Ethernet and USB Wi-Fi use standard IP sockets. Neither has RDMA hardware. The RDMA cgroup controller and all normal network protocols stay configured.

Mostly fewer high-speed interconnect and RDMA module files.

**Trade-off.** No InfiniBand, RoCE or RDMA transport. Verify normal NFS, SMB, Intel Ethernet and Realtek Wi-Fi remain.

### Narrow high-speed, cloud and obsolete wired adapter support

[41-ethernet](../tuning/41-ethernet.toml) · 40 requested settings · 183 effective differences · 27 visibility changes

Keep e1000e built in and retain e1000, igb, igc, Realtek PCI, USB Ethernet, Wi-Fi, virtual links, PHY support, tunnels and packet filtering. Remove individually identified obsolete PCI, hypercloud and data-centre families.

Fewer unused network modules on disk. Protocol stacks and connected network devices are unchanged.

**Trade-off.** The listed high-speed, virtual cloud, or legacy NICs will not work on this image. Rebuild for a hardware migration.

### Omit unrelated high-end PCI wireless devices

[42-wlan](../tuning/42-wlan.toml) · 2 requested settings · 4 effective differences · 7 visibility changes

The 2357:0109 USB adapter uses rtl8xxxu. Preserve Realtek, mac80211, cfg80211, regulatory signature checks, Intel and the common USB adapter families. Remove PCI-oriented ath11k and ath12k hardware families.

Only module size is expected to change while these adapters are absent.

**Trade-off.** An upgrade to these Qualcomm radios needs another build. Retain alternative USB networking for recovery.

### Remove management cards and non-PC interconnects

[50-server](../tuning/50-server.toml) · 5 requested settings · 31 effective differences · 1 visibility change

No BMC, IPMI, RapidIO, CompactPCI or IBM server hotplug slots exist on this mini PC. Keep standard PCIe hotplug, platform power management, WMI, HP BIOS information and thermal drivers.

Fewer server modules and a little built-in bus setup code.

**Trade-off.** No BMC/IPMI monitoring or server hotplug support. Standard ACPI power management remains.

### Exclude staging and industrial acquisition drivers

[51-specialty](../tuning/51-specialty.toml) · 2 requested settings · 129 effective differences · 23 visibility changes

COMEDI data acquisition boards and development-stage device drivers are not part of the measured desktop. The current Wi-Fi driver lives in the main Realtek tree. Keep the standard USB, HID, input and hardware monitoring frameworks.

Drops prototype and industrial driver modules. A staging menu switch itself contains no executable code.

**Trade-off.** Staging-only adapters and COMEDI devices need the original kernel. Check every loaded module plus the disconnected controller explicitly.

### Omit obsolete expansion buses

[52-legacy-buses](../tuning/52-legacy-buses.toml) · 2 requested settings · 12 effective differences · 1 visibility change

This PC exposes USB, PCIe and SATA, with no PC Card or IEEE 1394 controller. No changes to USB HIDs, xHCI, Thunderbolt, USB serial or Bluetooth.

Avoid unused bus and device modules and their dependency lists.

**Trade-off.** PCMCIA, CardBus and FireWire peripherals require a different build.

### Omit discrete instrumentation converters and sensor boards

[53-industrial](../tuning/53-industrial.toml) · 87 requested settings · 96 effective differences · 1 visibility change

No acquisition board, industrial SPI/I2C converter, resolver or air-quality sensor appears on the desktop. Leave IIO itself, HID sensors, the thermal subsystem, Intel ADC and all common USB input and audio drivers available.

Module tree savings only. Each exclusion follows the device model. An idle user-space reader is insufficient evidence.

**Trade-off.** The named external instrument chips need another kernel. Standard sound cards and USB microphones use ALSA, outside this group.

### Use the upstream compiler size profile

[60-size](../tuning/60-size.toml) · 2 requested settings · 2 effective differences · 0 visibility changes

The controlled GCC 14 comparison across eight objects favored -Os for linked-section inputs. Retain the generic x86-64 instruction baseline and kernel-managed SIMD restrictions.

Potentially smaller resident text, smaller module binaries and lower instruction-cache demand. Measure the full build separately.

**Trade-off.** Inlining, stack use and throughput can change. Check compiler warnings, hardening selectors, hot-path latency and recording stability separately.

### Use the in-tree Zstandard formats

[61-compression](../tuning/61-compression.toml) · 5 requested settings · 5 effective differences · 0 visibility changes

Switch the boot image to Zstandard. Enable Kbuild compression of all installed modules and use Zstandard like the stock Void files. Kmod supports zstd and the rescue kernel can use those tools.

Smaller files and potentially less boot I/O. The CPU still executes the decompressed code. This does not reduce the RAM size of an already loaded module.

**Trade-off.** Boot tools must understand zstd. Check depmod, modinfo, embedded config extraction and the initramfs contents with the exact staged tree.

### Sign the staged in-tree modules

[62-signing](../tuning/62-signing.toml) · 1 requested setting · 1 effective difference · 0 visibility changes

Address the previous unsigned module notice by letting Kbuild sign after stripping and before compression, using its new per-build private key. Keep stock SHA-512 and module enforcement policy.

Integrity and diagnostics only. Signatures add modest disk overhead, with no RAM saving assumed.

**Trade-off.** A new key changes artifact digests. Keep signing material private. Do not force signature enforcement or alter EFI trust. Check every signature offline and verify taint after a future boot.

## Reversing a group

Revert the corresponding tuning commit in an uninstalled development branch. Run `ether/scripts/configure --steps --preview`. Review all implicit changes, especially where several groups select the same helper. Regenerate the frozen candidate and both tables only after review. The build rejects drift against the reviewed snapshot. Never reuse a release name that has been installed.
