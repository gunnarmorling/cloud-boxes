# Ryzen 9 9950X benchmarking box

A desktop box built to order: AMD Ryzen 9 9950X (Zen 5, 16 cores with SMT, so 32
threads, on two 8-core chiplets, AVX-512), ASUS TUF Gaming B850-Plus WiFi, 32 GB
DDR5-6000 in two DIMMs, Samsung 9100 PRO 1 TB NVMe, be quiet! Dark Rock Pro 6. No
discrete graphics card: the display comes from the CPU's integrated graphics.

A homelab benchmarking box: [homelab/](../homelab/README.md) covers its install,
provisioning, maintenance and benchmark sessions, shared with every other box. This
page holds what is particular to this box. Its inventory name, SSH alias, key
(`~/.ssh/ryzen-9950x`) and host name are `ryzen-9950x`. It is on WiFi.

The board's manual is ASUS E24425
([PDF](https://content.abt.com/documents/168601/asus-motherboard-TUF-GAMING-B850-PLUS-WIFI-owners-manual.pdf));
page numbers below refer to it.

## Install notes

- **Display:** the firmware's screens (setup, the GRUB menu) appear only on the
  board's **DisplayPort** output. On HDMI the screen stays black until Linux drives
  it, and the white VGA Q-LED stays lit. The board's USB-C port carries no video.
- **Firmware setup:** **Del**; it opens in EZ mode, **F7** switches to the advanced
  view. The disk was empty, so the box booted the stick without changes to the boot
  order.
- **Q-LEDs:** top-right of the board along its right edge, beside the DIMM slots
  (layout item 18, pages 1-2 and 1-7): CPU red, DRAM yellow, VGA white, boot
  yellow-green. Beside the 8-pin CPU power connectors, top-left, an LED lights if
  that plug is not connected (item 19).
- **WiFi:** Realtek RTL8922AE (WiFi 7, driver `rtw89_8922ae`, interface `wlp8s0`),
  which needs the ASUS WiFi Q-Antenna screwed onto the rear panel.
- Hardware check from the installer console: `lscpu` shows the 9950X, 32 CPUs, 2
  threads per core and `avx512f`; `ip -br link` the 2.5GbE NIC (RTL8125, `eno1`) and
  the WiFi card; `lsblk` the NVMe (931.5 GiB).
- Fedora's automatic partitioning gives root 15 GiB of the 928.9 GiB LVM partition;
  the bootstrap playbook grows it ([02_provision.md](../homelab/02_provision.md) §1).

## Firmware

Version 1804 (2026-09-15). Changed from the defaults: AC power loss restores power
(Always On), ErP Ready disabled, so the box comes back on after an outage. Left at
their defaults: EXPO off, so the memory runs at 5600 MT/s rather than the kit's
6000; PBO Auto; SMT on.

## Clock

The kernel runs with `amd_pstate=disable` (`bench_kernel_args` in the inventory), so
the frequency driver is `acpi-cpufreq`. The CPU ignores the limits of the default
driver, `amd-pstate` in active mode: with the cap at 3.0 GHz, the driver wrote the
matching request (`max_perf=87` in `MSR_AMD_CPPC_REQ`) and a single thread still ran
at 5.54 GHz; turning boost off did not lower it either. With `acpi-cpufreq`, turning
boost off holds every core at the 4.30 GHz base clock. Its fixed clock levels are
4.30 and 3.00 GHz, with boost above them up to 5.75 GHz.

Boot defaults: governor `schedutil`, boost on (a single thread runs at 5.5 GHz), SMT
on with 32 CPUs online. `profiling-setup pin` turns SMT off and, with the pin at the
base clock, boost off.

### Calibrated clock

The 9950X holds its all-core clock at its 200 W package power limit, without
thermal throttling under the Dark Rock Pro 6. `acpi-cpufreq` can set no clock
between its levels, so the pin is the base clock, with boost off:

| | |
| --- | --- |
| Settled all-core clock | 4.78 GHz (16 cores, SMT off, boost on, 10 s tail); 86 °C (Tctl), 200.3 W |
| **Pin** | **4.30 GHz**, boost off, governor `performance` |
| Verified | 120 s all-core at the pin: 4.30 GHz, 70–75 °C, 0 thermal throttles |
| Measured | 2026-12-01, idle box, `calibrate 90`, `verify 120` |

Update this table after calibrating or verifying again ([03_benchmark.md](../homelab/03_benchmark.md#calibrated-clock)).

## Cooling

Four fans: the cooler's two Silent Wings (120 mm and 135 mm, the 135 mm between its fin
towers) on `CPU_FAN` and `CPU_OPT`, read as `fan1`/`fan2` and driven by `pwm1`/`pwm2`, and the
case's two Pure Wings 3 140 mm (front, rear) on one header, read as `fan6` and driven by
`pwm6`. The fan chip is a Nuvoton NCT6799D (driver `nct6775`). The board has no header for an
external temperature sensor. The chip's CPU temperature input (`temp8`, "PECI/TSI Agent 0
Calibration") reads about 11 °C below k10temp's Tctl, at idle and under load alike.

The BIOS curve takes the fans to full speed within seconds of any load. The inventory's
`fan_curve` replaces it ([04_maintain.md](../homelab/04_maintain.md#fan-curve)):

| Chip input | About Tctl | Output |
| --- | --- | --- |
| 20 °C | | 51 (20 %) |
| 74 °C | 85 °C | 64 (25 %) |
| 81 °C | 92 °C | 153 (60 %) |
| 84 °C | 95 °C | 255 |
| 89 °C | 100 °C | 255 |

with a hysteresis of 2 °C. Measured with the same points and no hysteresis (2026-12-03, case air about 28 °C): a
`./mvnw verify` of about 60 s keeps the fans near idle; ten minutes of `stress-ng` matrix
load on all 32 threads with boost on (about 200 W) settle at Tctl 92 °C with the fans at
about 60 % and no drop in clock; the same load pinned as the nightly run is (16 cores,
4.30 GHz) levels off at Tctl 69 °C with the fans at idle. With the fans held at idle
throughout, a build takes as long and peaks at Tctl 90 °C, and the sustained load holds
95 °C at about 5 % less clock.

## Nightly regression run

Runs on all 16 cores under the pin, as machine `ryzen-9950x`. Confining it to one
chiplet (CPUs 8–15 offline) was measured against that on 2026-12-01 and spread more:
median fork spread 0.93 % against 0.65 % over the multi-threaded readers' contenders
(`flat`, `narrow`, `nested-columns`), which also ran up to 20 % slower on 8 cores.
