# Where the module savings came from

Compare the staged Ether modules with the installed Genesis files. These totals exclude indexes, filesystem block rounding, directories and initramfs copies. The figures distinguish the number of drivers built, the contents of the modules and their packaging.

| Contribution | Files | MiB saved |
| --- | ---: | ---: |
| Packaging difference after normalizing both sets to Zstandard level 3 | All | 461.956 |
| Paths present only in Genesis | 1,067 | 52.798 |
| Changes to files present in both, with the same compression | 4,518 | 3.279 |
| Paths present only in Ether | 3 | -0.169 |
| **Net reduction in stored module bytes** | | **517.864** |

The first row is the difference between each tree’s actual file sizes and the sizes obtained by recompressing each decoded file at the same level. The next three rows use the normalized sizes. They include signature, metadata, compiler and configuration effects. Rounding may affect the displayed sum.

New module files are `mii.ko`, `nvme-core.ko`, `nvme.ko`. They can contain code that was previously built in.

## Omitted paths by source directory

| Subtree | Module files | Decoded MiB | Zstandard level 3 MiB |
| --- | ---: | ---: | ---: |
| `drivers/gpu` | 17 | 52.355 | 10.349 |
| `drivers/net` | 90 | 41.575 | 10.047 |
| `drivers/media` | 323 | 32.779 | 9.217 |
| `drivers/scsi` | 65 | 25.744 | 6.287 |
| `sound` | 127 | 13.190 | 3.627 |
| `drivers/infiniband` | 29 | 13.309 | 3.229 |
| `fs` | 17 | 9.542 | 2.079 |
| `drivers/staging` | 69 | 5.142 | 1.336 |
| `drivers/ata` | 61 | 3.952 | 1.308 |
| `drivers/iio` | 96 | 3.742 | 1.025 |
| `drivers/target` | 11 | 3.271 | 0.763 |
| `drivers/comedi` | 61 | 2.558 | 0.662 |
| `drivers/nvme` | 10 | 1.471 | 0.375 |
| `net` | 5 | 1.345 | 0.277 |
| `drivers/message` | 6 | 0.793 | 0.236 |
| `drivers/block` | 5 | 0.840 | 0.218 |
| `drivers/xen` | 10 | 0.749 | 0.192 |
| `drivers/char` | 8 | 0.728 | 0.182 |
| `drivers/firewire` | 4 | 0.776 | 0.181 |
| `drivers/rapidio` | 8 | 0.690 | 0.177 |
| `arch` | 3 | 0.658 | 0.158 |
| `drivers/hv` | 3 | 0.627 | 0.141 |
| `drivers/pci` | 6 | 0.301 | 0.077 |
| `drivers/platform` | 2 | 0.288 | 0.067 |
| `drivers/usb` | 3 | 0.223 | 0.063 |
| `drivers/vfio` | 1 | 0.199 | 0.062 |
| `drivers/pcmcia` | 3 | 0.236 | 0.055 |
| `drivers/crypto` | 1 | 0.196 | 0.054 |
| `drivers/vhost` | 1 | 0.151 | 0.043 |
| `drivers/hid` | 2 | 0.156 | 0.041 |
| `drivers/soundwire` | 1 | 0.123 | 0.037 |
| `lib` | 3 | 0.155 | 0.035 |
| `drivers/cpufreq` | 3 | 0.127 | 0.031 |
| `drivers/video` | 2 | 0.109 | 0.030 |
| `drivers/hwmon` | 2 | 0.082 | 0.022 |
| `drivers/soc` | 1 | 0.072 | 0.020 |
| `drivers/dma` | 1 | 0.073 | 0.019 |
| `drivers/input` | 2 | 0.066 | 0.018 |
| `drivers/tee` | 1 | 0.071 | 0.018 |
| `drivers/uio` | 1 | 0.040 | 0.012 |
| `drivers/acpi` | 1 | 0.038 | 0.010 |
| `drivers/firmware` | 1 | 0.035 | 0.010 |
| `drivers/watchdog` | 1 | 0.022 | 0.005 |

## Drivers loaded on the reference desktop

These are the largest modules by Genesis executable section size in the pre-build desktop inventory. The complete [per-module table](baseline-modules.tsv) uses the same normalized names for all three kernels. Built-in drivers such as e1000e are part of the kernel image.

| Executable sections | Void KiB | Genesis KiB | Ether KiB | Ether vs Genesis |
| --- | ---: | ---: | ---: | ---: |
| `i915` | 2,162.2 | 2,162.2 | 1,680.5 | -22.3% |
| `btrfs` | 1,101.6 | 1,101.6 | 898.0 | -18.5% |
| `mac80211` | 721.9 | 721.9 | 609.1 | -15.6% |
| `cfg80211` | 556.3 | 556.3 | 455.6 | -18.1% |
| `kvm` | 506.6 | 506.6 | 413.0 | -18.5% |
| `ext4` | 499.9 | 499.9 | 417.7 | -16.4% |
| `bluetooth` | 488.2 | 488.2 | 354.7 | -27.3% |
| `drm` | 273.0 | 273.0 | 228.7 | -16.2% |
| `kvm_intel` | 229.6 | 229.6 | 115.4 | -49.7% |
| `nf_tables` | 204.5 | 204.5 | 161.9 | -20.9% |
| `usbcore` | 155.3 | 155.3 | 122.1 | -21.4% |
| `libata` | 154.6 | 154.6 | 127.3 | -17.7% |
| All 174 modules | 10,218.6 | 10,218.6 | 8,199.5 | -19.8% |

Code bytes sum ELF sections with both SHF_ALLOC and SHF_EXECINSTR flags, including initialization and exit code. This excludes writable data, read-only tables, BTF and most other metadata. The loader can discard initialization code, align sections to pages and make further allocations. These are file measurements. See [the diskless trials](GUESTS.md) for loaded module sizes and the separate availability estimates.
