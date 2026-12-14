# Benchmarking boxes — Benchmark sessions

Covers the boxes in the `benchmarking` group. Clock pin, SMT, PMU access and quiet
background timers are set per session and reverted afterwards, by
`/usr/local/sbin/profiling-setup` (source `ansible/roles/bench_host/files/profiling-setup`,
installed by the `bench_host` role). Every session runs that one copy against one
saved state, `/run/profiling-setup.state`, which a reboot clears.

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

For throughput numbers use `pin`, plus the `perf_event_paranoid` sysctl for
profilers, rather than `apply`: `apply` turns turbo off, which holds the base clock,
far below the sustainable clock on a power-limited box such as the N300. An `apply`
or pin left unrestored leaves every later number slow with nothing in the result
announcing it; `profiling-setup status` shows it. Calibrate only on an idle box
([04_maintain.md](04_maintain.md) has the idle checks).

Profiler recipes and the bottleneck-classification method are in the Claude skill's
[`references/profiling.md`](../n300/claude-skill/references/profiling.md); the benchmarks
themselves are documented in the
[hardwood-benchmarks README](https://github.com/hardwood-hq/hardwood-benchmarks#readme).

## The measurement lease

A box runs one measurement at a time. Every measurement holds the box's lease exclusively
for its whole length, and every `hw-build` build holds it shared: builds run side by side,
but never beside a measurement. The lease is a flock on the file `/etc/bench-lease` names
(`~/nightly/lock`, the nightly job's lock). The nightly job and `quick-vs-nightly.sh` of the
Hardwood repository take it with `flock` themselves; everything else goes through
`/usr/local/bin/bench-lease` (source `ansible/roles/bench_host/files/bench-lease`, installed
by the `bench_host` and `hardwood_builds` roles):

```bash
bench-lease run --pin -- <cmd…>      # measure: pin the clock, run, restore the clock
bench-lease run -- <cmd…>            # measure on the clock as it is
bench-lease run --shared -- <cmd…>   # build (hw-build does this)
bench-lease ready [--shared]         # would `run` start now? Says why not.
bench-lease check [--shared]         # is the lock free for this mode? Names the holder.
bench-lease held-by-caller           # does the caller, or one of its ancestors, hold it?
bench-lease holder                   # who holds it; nothing while it is free
```

`holder` prints one line per holder: its command, unit, how long it has held the lease, and
its owner, the label in its environment. `run --owner LABEL` sets that label
(`BENCH_LEASE_OWNER`), and `hw-build start` passes it on to its build. A Claude session labels
its runs `claude:<session id>:<task>`, so that a run outliving its session can be traced to
the session's transcript. A holder without a label shows the address its SSH session came from.

`run` refuses rather than waits while the lease is held, the clock is pinned, the nightly job
runs or starts within 20 minutes, or, for an exclusive run, a JVM runs. A command still running
20 minutes before the next night is stopped. A `run` whose caller already holds the lease runs
inside that holding. A measurement of several steps runs as one command (a script), so that
nothing starts between its steps.

`profiling-setup calibrate` and `verify` load every core for minutes, so they start again under
`bench-lease run` unless their caller holds the lease. `apply`, `restore` and `pin` refuse while
the lease is held by anyone but their caller. `profiling-setup status` names the holder.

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

A pin the CPU does not follow shows as a clock above the pin: a CPU can ignore the
limits of its frequency driver. Such a box gets the kernel arguments that select a
driver it follows (`bench_kernel_args` on its inventory line), is calibrated after
rebooting with them, and its page says why ([ryzen-9950x](../ryzen-9950x/README.md#clock)).
A pin at or below the base clock also turns boost off, the limit such a driver offers.

Record the result on the box's page. Without a saved calibration `pin` fails, and
with it every night of the nightly job. Calibrate and verify again after a firmware
update, when the ambient temperature changes noticeably, or before publishing an
absolute figure.

## Nightly regression run

The `hardwood_nightly` role ([02_provision.md](02_provision.md)) installs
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
| GitHub tokens, to push results and open alert issues | `~/nightly/token-results`, `~/nightly/token-issues`; put there by hand ([README](README.md#adding-a-nightly-box)) |
| Options (`--no-alert` while calibrating, `--commit <sha>`) | `hardwood_nightly_args` |
| How long after its start a night may begin side-by-side runs and backfills | `NIGHTLY_DEADLINE_MIN` in `nightly.sh`'s environment, 180 minutes by default; the role sets none |
| The hardwood-benchmarks ref it runs | `hardwood_nightly_bench_ref` |
| The machine's name: its directory in hardwood-benchmark-results and its failing-night issue | the box's inventory name, or `hardwood_nightly_machine` on its line in `ansible/hosts.homelab`; written to `/etc/hardwood-benchmarks/machine` |

A night starts only when no JVM runs and nobody else pinned the clock, and a JVM
outside the service during the run voids it; a skipped or voided night writes a
report saying why. `systemctl list-timers hardwood-nightly.timer` shows the next
run, `journalctl -u hardwood-nightly` the last ones.

