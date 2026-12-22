# Stock baseline and comparison

> This page covers v0.1 Genesis. See the [v0.2 Ether guide](ether/TESTING.md) for the new release.

The first read-only snapshot preceded build dependency installation. Linux 6.18.69_1 had 7.6 GiB usable memory, approximately 4.2 GiB available, no swap, 211 GiB free on the root filesystem, four CPUs online and load averages 2.53, 2.92 and 2.89. CPU package temperature was 46 °C at a subsequent audit reading. The SSD scheduler was mq-deadline. Intel P-state was active, powersave selected and turbo allowed. This was a running desktop.

The [timed sample](reports/baseline.json) was taken before kernel compilation during toolchain and source preparation. It includes background activity. No workload was suspended to get a lower number.

| Metric | Void 6.18.69_1 | hollow |
|---|---:|---:|
| Available memory | 5,411,952 KiB | Pending |
| CPU busy over sample | 35.8% | Pending |
| I/O wait | 3.93% | Pending |
| CPU package temperature | 44 °C | Pending |
| 5 ms sleep overshoot p50 | 71.9 µs | Pending |
| p95 | 168.1 µs | Pending |
| p99 | 437.4 µs | Pending |
| Worst observed | 3,158 µs | Pending |

scripts/baseline measures 1,000 Python sleep intervals with a monotonic clock. It includes interpreter overhead. It does not measure display latency or real-time guarantees. A preexisting boot log was not available for reliable startup timing.

## Repeatable trial

1. Only after approved manual boots, compare the stock kernel, hollow and optionally hollow with voluntary preemption. Use the same X11 session, power settings, ambient conditions, replay state, browser tabs and network protection.
2. Wait the same five minutes after login. Run scripts/baseline five times per condition without a kernel build. Record medians and ranges. Repeat under an identical local workload. Keep the desktop usable throughout.
3. Time the interval from manual GRUB selection to a usable bspwm session with a stopwatch. Exclude menu wait and firmware time. Check application launch times, compositor stutter, audio dropouts, GPU recorder frame loss, temperatures and memory pressure during a comparable session.
4. Test cold and warm starts separately when additional reboots are authorized. Avoid cache dropping, stress tests, reboot loops or unapproved suspend. Record failures and recover before tuning.
5. Prefer Void if hollow regresses reliability, network protection or responsiveness. Evaluate ZRAM independently to avoid changing two variables at once.

## First hollow session

On 20 December 2026, after more than five minutes of uptime, five consecutive short samples were collected in the live desktop session. [Recorded samples](reports/genesis-first-boot.json) include the normal background load. Instant replay reported active. Memory pressure was zero at the subsequent check. These are the medians of the five samples.

| Metric | hollow 6.18.69-hollow |
|---|---:|
| Memory available | 6,955,844 KiB (6.63 GiB) |
| CPU busy | 24.57% |
| I/O wait | 6.76% |
| CPU package temperature | 41 °C |
| 5 ms sleep overshoot p50 | 111.5 µs |
| p95 | 171.8 µs |
| p99 | 251.6 µs |

The first Void sample ran during build preparation with different uptime, I/O and application load. No speed or RAM improvement can be inferred. No controlled first-boot time, game frame times or long-duration thermal data were collected.
