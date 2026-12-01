# Benchmarking boxes — Benchmark sessions

For the boxes in the `benchmarking` group. Clock pinning, PMU access and quiet background timers are applied per session and
reverted afterwards, not configured permanently on the box. The `bench_host` role
([provision.md](provision.md)) installs the tool for this as `/usr/local/sbin/profiling-setup`; its source is
`ansible/roles/bench_host/files/profiling-setup`. Every session on the box runs
that one copy, which keeps its saved state in `/run/profiling-setup.state`
(cleared at boot).

| Command | Effect |
| --- | --- |
| `profiling-setup status` | Current values, the saved calibration, whether profiling mode is active. No root needed. |
| `profiling-setup check` | Readiness self-test: PMU counts cycles, hsdis in the active JDK, clock, temperature, cumulative thermal throttles. |
| `sudo profiling-setup pin` | SMT off, governor `performance`, `scaling_max_freq` capped at the saved calibration; boost off as well when the pin is at or below the base clock. |
| `sudo profiling-setup apply` | SMT off, `perf_event_paranoid=1`, `kptr_restrict=0`, `nmi_watchdog=0`, governor `performance`, turbo off, THP `madvise`; stops the `dnf-makecache`, `fstrim` and `dnf5-automatic` timers that were running. `PARANOID=0` also allows unprivileged `perf -a`; `ASLR_OFF=1` disables ASLR. |
| `sudo profiling-setup calibrate [secs] [--pin] [--save]` | With SMT off, load on every core; prints temperature and mean clock every 5 s, measures the clock the package settles at once its power limit holds, and suggests a pin at 97 % of it. On a driver with fixed clock levels (`acpi-cpufreq`) the suggestion is rounded down to one. `--pin` applies it, `--save` writes it to `/etc/profiling-setup.conf` for `pin`. |
| `sudo profiling-setup verify [secs] [--clock GHz]` | Holds the saved pin (or `--clock`) under all-core load for `secs` (default 300), printing temperature and mean clock every 5 s, then reports whether over the last minute the clock stayed within 2 % of the pin and nothing throttled, and how the temperature moved; puts the box back as it was. |
| `sudo profiling-setup guard -- <cmd…>` | Runs the command, then reports thermal throttles and the busy clock against the sustainable base (`SUSPECT` = power-limited). |
| `sudo profiling-setup restore` | Reverts everything `apply`, `pin` and `calibrate --pin` changed. |

`apply`, `restore`, `pin`, `calibrate` and `verify` take a lock (`/run/profiling-setup.lock`) and refuse to start while another of them runs; `calibrate` and `verify` also refuse while a pin or `apply` holds.

For comparable throughput numbers, combine `pin` with the `perf_event_paranoid`
sysctl rather than using `apply`: `apply` turns turbo off, and the pin sits above
the base clock. Run `calibrate` only on an idle box, and restore only when no one
else is measuring ([maintain.md](maintain.md) has the idle checks).

Profiler recipes and the bottleneck-classification method are in the Claude skill's
[`references/profiling.md`](../n300/claude-skill/references/profiling.md); the benchmarks
themselves are documented in the
[hardwood-benchmarks README](https://github.com/hardwood-hq/hardwood-benchmarks#readme).

## Calibrated clock

A box's sustainable all-core clock is measured once and pinned from then on. On an
idle box:

```bash
sudo profiling-setup calibrate 90 --save
```

writes the pin to `/etc/profiling-setup.conf`, which `pin` reads. Then check that the
CPU follows it:

```bash
sudo profiling-setup verify
```

A pin the CPU does not follow shows as a clock above the pin. A CPU can ignore the
limits of its frequency driver: the Ryzen 9 9950X ignores those of `amd-pstate` and
follows `acpi-cpufreq`'s boost switch, which a pin at or below the base clock turns
off. A box like that gets the kernel arguments that select the driver it follows
(`bench_kernel_args` on its inventory line, e.g. `amd_pstate=disable`), and is
calibrated after rebooting with them. Record the result in the box's page (the N300's in [n300/README.md](../n300/README.md#calibrated-clock)).
Without a saved calibration `pin` fails, and with it every night of the nightly job
([below](#nightly-regression-run)). Re-calibrate after a BIOS update that may change
the power limit ([maintain.md](maintain.md)), when the ambient temperature changes
noticeably, or before publishing an absolute figure.

SMT stays off while the pin or `apply` holds, so a box with SMT measures on its
physical cores only; `restore` turns it back on.

A turbo-off `apply` pins the CPU's base clock, which on a power-limited box is far
below the sustainable clock, so prefer `pin` for throughput numbers. One that was
never restored leaves every JMH number slow with nothing in the result announcing
it: compare `scaling_max_freq` against `cpuinfo_max_freq` before trusting an
absolute figure.

## Nightly regression run

The `hardwood_nightly` role ([provision.md](provision.md)) installs
`hardwood-nightly.timer`, which starts `hardwood-nightly.service` as `build` at
03:00, the box's local time (`hardwood_nightly_time`). The service runs `nightly.sh` from a checkout of hardwood-benchmarks under
`~/nightly`: it measures Hardwood's `origin/main` with the nightly regression
profile on the pinned clock, records it into `hardwood-benchmark-results`, lets
Apache Otava find change points, confirms new regressions, pushes the results,
the night's report and the history page, and opens a Hardwood issue per confirmed
regression. The hardwood-benchmarks README describes the job.

| Item | Where |
| --- | --- |
| Clones, each night's output and log, backfill queue, lock | `~/nightly` (`runs/<date>-<time>/nightly.log`) |
| Fine-grained GitHub token, Contents read and write on hardwood-benchmark-results only, to push | `~/nightly/token-results`, mode 600; not managed by Ansible |
| Fine-grained GitHub token, Issues read and write on hardwood only, to open alert issues | `~/nightly/token-issues`, mode 600; not managed by Ansible |
| Options (`--no-alert` while calibrating, `--commit <sha>`) | `hardwood_nightly_args` |
| The hardwood-benchmarks ref it runs | `hardwood_nightly_bench_ref` |
| The machine's name: its directory in hardwood-benchmark-results and its failing-night issue | the box's inventory name, or `hardwood_nightly_machine` on its line in `ansible/hosts.homelab`; written to `/etc/hardwood-benchmarks/machine` |

A night starts only when no JVM runs and nobody else pinned the clock, and a JVM
outside the service during the run voids it; a skipped or voided night writes a
report saying why. `systemctl list-timers hardwood-nightly.timer` shows the next
run, `journalctl -u hardwood-nightly` the last ones.

