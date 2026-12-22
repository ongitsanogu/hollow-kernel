# Ether on the reference desktop

The physical system booted `6.18.69-hollow-ether` on 21 December 2026. The embedded configuration matched the [frozen file](../configs/ether.config). The machine retained independently selectable stock and Genesis entries and the stock default.

## Target

| Component | Reference hardware and driver |
| --- | --- |
| CPU and RAM | Intel Core i5-6600T, Skylake, four cores, Intel P-state, 8 GiB |
| Graphics | Intel HD 530, i915, HDMI, X11 and bspwm |
| Storage | UEFI, GPT, SATA SSD, AHCI, ext4 |
| Network | Realtek RTL8192EU USB via rtl8xxxu, Intel I219-LM via built-in e1000e |
| Audio | Intel HDA, analog headphones, optional USB controller microphone |
| System | Void Linux x86_64-musl with runit |

The package review checked all 4,538 files and verified 4,521 SHA-512 module signatures against the certificate embedded in the kernel. Driver resolution agreed across the three releases for 154 nonempty device aliases on ten buses. The initial ramdisk included 94 matching drivers. The boot image has no claim of trust under Secure Boot.

## First boot

The attended diagnostic recorded **22 passes and one skip**. The kernel was untainted. The log scan found zero kernel faults, storage errors, graphics faults or module signature warnings. The root filesystem reported zero ext4 errors. The desktop responded, VA-API exposed H.264 encoding and decoding, and the PC headphone jack was the selected output.

Wi-Fi connected. The live firewall policies and exceptions, recent WireGuard handshake, IPv4 and IPv6 tunnel routes, DNS and VPN exit checks passed. The test kept the tunnel up. Ethernet was bound without carrier. The USB controller was absent, so the microphone check was skipped. Recording quality, replay, playback, controller reconnects, cabled Ethernet, suspend and resume still need testing. See the [physical comparison protocol](../TESTING.md).

The test guest and the desktop lacked the wireless regulatory database at inspection. The USB adapter firmware was present. Check channel availability and reconnect behavior on the target.

The CPU still reported missing microcode for Gather Data Sampling during the test. The configuration keeps mitigation support. Check microcode and security updates for the actual target before adoption.

## Memory

The Genesis inventory and the Ether session contained the same 174 module names. Each column describes a single physical boot.

| MiB | Genesis | Ether | Change |
| --- | ---: | ---: | ---: |
| MemTotal | 7,825.05 | 7,831.44 | +6.39 |
| Sum of size fields in /proc/modules | 25.60 | 20.91 | −4.69 |

The module total fell by 18.3%. Its size fields omit some driver allocations. Adding the two changes would misrepresent available RAM. A 30.5-second Ether sample on an active desktop measured a median 854.33 MiB for MemTotal minus MemAvailable with approximately 15.7% CPU busy time. The historical Genesis clean login measured 562.4 MiB under different conditions. A matched idle comparison is still pending.
