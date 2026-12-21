# Timing the boot to the lab program

**Ether reached the test program later on median in both emulated series.** Do not count a smaller boot image as a startup improvement. The time to reach a usable desktop on the Intel machine remains unknown.

The [main lab](GUESTS.md) included nine minimal boots. A second series used nine more minimal boots with the kernel order reversed, rotated so that each release went first once. Both series used identical kernel files for each release, the same application binary, the same compressed minimal ramdisk, four virtual CPUs, 512 MiB of guest memory and single-threaded QEMU TCG. The second series ran only minimal boots. [Per-boot results](boot-timing.tsv) include the file digests and measured times.

The first three data columns give the time in seconds on the guest boot clock at the start of the test program. Values are the median and range of three independent boots per kernel per series.

| Series | Void | Genesis | Ether |
| --- | ---: | ---: | ---: |
| Minimal boots within the full comparison | 3.945 [3.923, 3.964] | 3.888 [3.351, 3.972] | 5.088 [4.567, 9.416] |
| Additional minimal boots only | 7.813 [4.828, 8.574] | 7.554 [7.158, 7.571] | 9.393 [6.708, 9.525] |

All three releases varied between series. CPU emulation and host scheduling affect these times. Even the order of the fastest kernel changed between individual runs. The measurements exclude firmware, a normal root mount, login, display startup and user applications.

## One interval with a repeatable difference

The next table measures elapsed guest log time in seconds from the message about freeing unused decrypted memory to the message about freeing the init section. The messages originate in the boot-time memory release path in `arch/x86/mm/init.c`. Each row summarizes three boots.

| Series | Void | Genesis | Ether |
| --- | ---: | ---: | ---: |
| Full comparison | 0.218 [0.218, 0.225] | 0.222 [0.188, 0.231] | 0.797 [0.779, 1.385] |
| Additional minimal boots only | 0.393 [0.229, 0.395] | 0.366 [0.226, 0.370] | 1.158 [0.926, 1.161] |

All 18 logs reported successful kernel mapping checks. The two timestamps bracket multiple operations, including mapping changes and releasing pages. They do not isolate any one routine. Kernel log timestamps and the program’s boot clock are separate measurements.

## Checking the compiler hypothesis

In `mm/page_alloc.c`, `free_reserved_area` can fill an entire page before releasing it. The built Genesis object uses `rep stosq` in that function. The Ether object uses `rep stosb`. The diagnostic checks both compiled objects, then measures those two fill instructions on private userspace memory. This does not read freed pages or touch the kernel under test.

The test fills 768 aligned pages of 4 KiB each, alternating instruction order between paired observations. It first touches the memory, warms both paths and checks every output byte outside the timed region. The native test makes 32 passes per sample and divides by 32. Three separate diagnostic boots use one pass per sample in each guest, with the same binary across guests. Times are medians and ranges in **milliseconds per 3 MiB**. [Raw measurements](fill.tsv) include pass counts.

| Environment | Pairs | Byte stores | Quadword stores |
| --- | ---: | ---: | ---: |
| Desktop CPU in userspace | 12 | 0.920 [0.476, 1.148] | 0.802 [0.588, 1.062] |
| Void guest | 6 | 8.931 [7.949, 10.560] | 1.887 [1.623, 2.830] |
| Genesis guest | 6 | 8.010 [7.750, 8.779] | 1.816 [1.570, 2.056] |
| Ether guest | 6 | 7.865 [7.724, 8.934] | 1.612 [1.562, 2.035] |

The native ranges overlap. The emulated instruction cost differs by a few milliseconds per 3 MiB. This isolated result cannot account for the hundreds of milliseconds between the two kernel log markers. It also excludes page-table work, kernel allocators and code-page handling by the emulator. The cause remains unresolved. Changing the allocator compiler policy or relaxing memory protection on this evidence would be premature.

## Next check

Time three or more actual boots of each release under the [physical protocol](../TESTING.md). Compare storage, login and the early kernel stages separately. If Ether repeatedly takes longer, retain a working kernel for daily use and investigate on a new branch. Keep the current images and mitigation policy intact.
