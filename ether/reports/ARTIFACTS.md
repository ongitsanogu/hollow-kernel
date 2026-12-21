# Artifact comparison

Each column refers to the matching Linux 6.18.69 release. File sizes use binary MiB. Deltas compare Ether with Genesis. Raw bytes are recorded in [sizes.json](sizes.json).

| Metric | Void | Genesis | Ether | Change |
| --- | ---: | ---: | ---: | ---: |
| Boot image | 14.188 | 14.188 | 9.926 | -30.0% |
| Decoded x86 boot payload | 55.045 | 55.045 | 48.885 | -11.2% |
| Boot payload at Zstandard level 3 | 15.908 | 15.908 | 12.871 | -19.1% |
| Module files | 5,585 | 5,585 | 4,521 | -19.1% |
| Stored module files | 158.866 | 616.722 | 98.858 | -84.0% |
| Decoded module files | 621.068 | 616.722 | 370.269 | -40.0% |
| Same Zstandard level 3 per file | 158.600 | 154.602 | 98.694 | -36.2% |
| 174 baseline module files decoded | 56.059 | 55.923 | 49.862 | -10.8% |
| Module tree including indexes | 165.798 | 623.494 | 104.416 | -83.3% |
| Allocated blocks for regular files | 177.148 | 634.492 | 113.680 | -82.1% |
| Matched dracut rehearsal | 17.033 | 16.629 | 16.637 | +0.05% |
| Drivers in rehearsal | 92 | 92 | 94 | +2.2% |
| Firmware payload in rehearsal | 3.983 | 3.983 | 3.983 | 0% |

## Section sizes in each boot image

The x86 header locates the compressed ELF payload. Each payload contains its reviewed kernel configuration. Ether also contains the exact certificate used for the module checks. The section table measures the payload after decompression. Host debug files and package metadata are excluded.

| ELF section or group | Void | Genesis | Ether | Change |
| --- | ---: | ---: | ---: | ---: |
| .text | 15.848 | 15.848 | 12.831 | -19.0% |
| .rodata | 6.868 | 6.868 | 5.143 | -25.1% |
| .data | 3.393 | 3.393 | 3.207 | -5.5% |
| .bss | 4.258 | 4.258 | 3.590 | -15.7% |
| .BTF | 4.943 | 4.943 | 4.903 | -0.8% |
| .data..percpu | 0.207 | 0.207 | 0.203 | -1.9% |
| .init.text | 0.572 | 0.572 | 0.495 | -13.4% |
| .init.data | 1.164 | 1.164 | 1.091 | -6.2% |
| orc | 4.716 | 4.716 | 4.034 | -14.5% |

## Interpretation

Void and Genesis use gzip boot payloads. Ether uses Zstandard. The normalized boot comparison recompresses the same decoded x86 payload used for the section analysis, including alignment padding and relocation data but excluding the boot wrapper. Those recompressed measurements are in memory only. No new boot files are made.

The original Void module files are Zstandard compressed. Genesis stores ordinary ELF files. Ether strips debug information, signs and compresses its modules. Recompressing each decoded file in memory with one Zstandard setting isolates some of the packaging effect. Signatures, linked code, build metadata and driver selection still differ.

The 174-file subset matches the modules seen in the pre-build inventory by normalized name. Decoded file bytes include relocation, symbol and other information. A module can allocate additional memory after loading. On-disk sizes cannot be subtracted from a live RAM reading. See [the module breakdown](MODULES.md) for normalized savings and executable sections.

Executable code and fixed tables can affect resident memory. Kernel mapping alignment, reclaimable init sections, per-CPU replication and the direct map complicate the relationship. The BSS reserves space even though its bytes do not occupy the compressed file. The ORC group includes unwind tables and the lookup structure. Use matched guest availability and eventually measured desktop data for runtime conclusions.

All three rehearsal images use the same explicit boot driver list, dracut modules and single-threaded Zstandard level 3. They include i915, simpledrm and Skylake firmware, and omit automatic discovery of unrelated DRM cards. NVMe is built into the two references and modular in Ether. Each included module was checked byte for byte against its source tree. No rehearsal writes a system image.

The Ether rehearsal was +8,344 bytes relative to the matched Genesis rehearsal. The smaller driver files did not materially change this total.

The actual installed reference images differ in construction. The Void initramfs is 30.26 MiB and Genesis is 165.59 MiB. Their sizes come from file metadata. The earlier generic Genesis rehearsal copied unrelated GPU firmware. Most of that cost can be avoided by selecting boot drivers explicitly, even with Genesis. Any future approved installation needs a separately validated final image.
