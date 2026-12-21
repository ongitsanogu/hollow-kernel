# 4 GiB LZ4 ZRAM evaluation

## Method

Only the diskless guests used swap. Each kernel had 3 boots with the device on and 3 off. Both sides loaded the same drivers and used byte-identical per-kernel test ramdisks. The enabled side selected LZ4, provisioned 4,294,967,296 bytes and ran mkswap and swapon inside the guest. Zswap stayed off and swappiness stayed at 60. The host remained unchanged.

Each child touched 192 MiB of anonymous memory in a new cgroup. The first 1,024, 3,072 or 4,096 bytes of each 4 KiB page were deterministic pseudorandom data, followed by zeros. The test lowered memory.high to 96 MiB, sampled after the reclaim attempt, released the threshold and reread the entire allocation. Every checksum matched. This is a bounded reclaim test. It does not simulate real application data or establish throughput on the Intel CPU.

## Idle cost and pressure

The first table estimates initialization cost from the change in guest MemAvailable after the drivers had loaded. The cost includes swap setup. The second compares available memory across paired boots after pressure, including device overhead. Positive numbers mean more memory was available with ZRAM. Memory figures are in MiB. Parentheses and brackets after a median show the range across rounds. A range spanning zero gives no consistent direction in this sample.

| Kernel | Initialization cost | Off, cgroup after first reclaim | On, cgroup after first reclaim |
| --- | ---: | ---: | ---: |
| Stock | 19.66 (18.19–22.12) | 192.38 | 95.88 |
| Genesis | 20.25 (19.64–21.36) | 192.38 | 95.88 |
| Ether | 22.27 (19.78–23.65) | 192.38 | 95.88 |

| Kernel | Random prefix | Swapped | Compressed data | Allocated pool | Available on minus off | Revisit off / on, guest ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Stock | 1 KiB | 96.50 | 24.86 | 25.43 | +52.69 [+46.58, +56.95] | 244.07 / 3217.54 |
| Stock | 3 KiB | 96.50 | 73.22 | 75.08 | +2.33 [-2.31, +7.41] | 235.87 / 2807.32 |
| Stock | 4 KiB | 96.50 | 96.50 | 96.52 | -8.37 [-12.67, -5.03] | 240.20 / 2562.01 |
| Genesis | 1 KiB | 96.50 | 24.86 | 25.43 | +47.68 [+47.60, +49.00] | 217.19 / 2550.98 |
| Genesis | 3 KiB | 96.75 | 73.41 | 75.27 | +1.12 [-6.30, +7.81] | 205.69 / 2696.72 |
| Genesis | 4 KiB | 96.50 | 96.50 | 96.52 | -12.23 [-22.29, -9.44] | 206.42 / 2423.47 |
| Ether | 1 KiB | 96.50 | 24.86 | 25.43 | +49.34 [+48.79, +55.37] | 306.57 / 3228.73 |
| Ether | 3 KiB | 96.75 | 73.41 | 75.27 | +3.89 [+2.76, +9.77] | 237.20 / 3376.49 |
| Ether | 4 KiB | 96.50 | 96.50 | 96.52 | -8.33 [-22.52, -5.32] | 232.92 / 3143.14 |

The [kernel ZRAM guide](https://docs.kernel.org/admin-guide/blockdev/zram.html) describes the logical device capacity and its mm_stat counters. The pool includes allocation overhead. For incompressible pages, the driver can keep the original page. The compressed-data counter also includes those page bytes. The measured change in overall availability also reflects fixed tables, the guest kernel and previous trials. [Raw trials](guest-pressure.tsv) include the reclaim call duration, actual pool usage, swap activity and readback checks. Guest timings represent software emulation only. These trials cover one small workload under reclaim, never filling the full logical device.

The reference desktop kept swap off for its first test. These pressure trials used emulated guests only.
