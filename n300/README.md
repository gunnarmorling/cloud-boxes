# N300 benchmarking box

A local, silent, always-on x86 box (MINIX NEO Z300-0dB, Intel N300, 8C/8T
Gracemont, no SMT, single memory channel, ~7 W fanless) for **JIT codegen
inspection** and **scalar/AVX2 perfasm**. AVX-512 codegen and bandwidth-bound
scaling live on the rented AX162 EPYC, not here.

A homelab benchmarking box: [homelab/](../homelab/README.md) covers its install,
provisioning, maintenance and benchmark sessions, shared with every other box. This
page holds what is particular to the N300. Its inventory name, SSH alias, key
(`~/.ssh/n300`) and machine name in hardwood-benchmark-results are `n300`.

[`homelab/profiling-skill/`](../homelab/profiling-skill/SKILL.md) is a Claude Code skill for
profiling on this box and the other homelab boxes (see the repo [README](../README.md#using-the-homelab-boxes)).

## Install notes

- Firmware setup: **Del**. The box ships with
  Windows, so the USB stick goes above "Windows Boot Manager".
- WoL and RTC wake are supported, so it can be woken remotely once headless.
- It carries an embedded Windows OEM license in the MSDM table
  ([01_install.md](../homelab/01_install.md) §4).
- Hardware check from the installer console: `lscpu` shows the N300, 8 cores, AVX2
  and no AVX-512; `ip link` the 2.5GbE NIC (RTL8125); `lsblk` the NVMe (477 GiB).
- Fedora's automatic partitioning gives root 115 GiB of the 477 GiB; the bootstrap
  playbook grows it ([02_provision.md](../homelab/02_provision.md) §1).

## Clock

Boot defaults: 3.8 GHz ceiling (`cpuinfo_max_freq`), governor `powersave`, 0.80 GHz
base clock. A turbo-off `apply` that was never restored leaves the box at 0.80 GHz
and every JMH number about 2× slow.

### Calibrated clock

The N300 is power-limited at a fixed PL1, so its sustainable all-core clock is a
property of the box and can be pinned directly instead of re-measured:

| | |
| --- | --- |
| Settled all-core clock | 1.59 GHz (8 cores, 10 s tail); 53 °C, 7.2 W (PL1 7.0 W), 0 thermal throttles |
| **Pin** | **1.50 GHz** (`scaling_max_freq=1500000` on every core), governor `performance` |
| Verified | 120 s all-core at the pin: 1.50 GHz, 52–53 °C, 0 thermal throttles (2026-12-01) |
| Measured | 2026-09-24, idle box, `calibrate 90` |

Update this table after calibrating or verifying again ([03_benchmark.md](../homelab/03_benchmark.md#calibrated-clock)).

## Division of labor

- **N300 (this box):** codegen inspection, inlining, scalar/AVX2 perfasm. Silent,
  always-on, fixed clock. Single-channel + AVX2 by design. Don't read scaling
  efficiency off it.
- **AX162 EPYC (rented, monthly):** AVX-512 codegen, memory-bandwidth-bound
  scaling, `perf c2c` at server fidelity, the real scale-out curves.
- **GCP `-metal` (hourly):** zero-commitment one-offs; Intel Sapphire Rapids
  comparison vs the AMD side.
