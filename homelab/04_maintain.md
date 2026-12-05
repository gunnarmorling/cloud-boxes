# Homelab box — Maintenance

Keeping a provisioned homelab box up to date: packages and kernel, JDKs, async-profiler,
firmware, Fedora release upgrades.

On a benchmarking box, updates change the measurement environment: a new kernel, `perf` or JDK can move
benchmark numbers. Update between measurement series, never during one, and
re-run the baseline side of any A/B afterwards instead of reusing old logs.

**Check the box is idle first.** Another session may be mid-run, and a reboot or
a JDK switch under it corrupts the measurement. Gate on it rather than reading
it:

```bash
who                                          # foreign SSH sessions?
pgrep -a java && echo BUSY                   # any JVM = someone is measuring or building
profiling-setup status | tail -1             # "profiling mode active" = a pin or apply holds
bench-lease holder                           # a measurement holds the lease (03_benchmark.md)
```

## Fedora packages and kernel

```bash
sudo dnf upgrade --refresh
sudo dnf needs-restarting -r          # exit 1 = reboot required
sudo systemctl reboot
```

After the reboot, confirm the new kernel and that `perf` matches it (`perf` is
versioned with the kernel and misbehaves against an older running one):

```bash
uname -r; perf --version
systemctl is-system-running; systemctl --failed
```

A reboot resets all per-session state: `perf_event_paranoid` returns to 2, any
clock pin, turbo and SMT setting return to the box's defaults (listed on its page),
and stopped timers restart. That also clears a stale pin left by an unrestored
session; kernel arguments from `bench_kernel_args` stay.

If a new kernel fails to boot, the previous ones stay installed; pick one in the
GRUB menu (needs a monitor, as in [01_install.md](01_install.md) §3).

## JDK (SDKMan)

Fedora's dnf does not touch the SDKMan JDKs. After `sdk selfupdate`, install the new
build as in [02_provision.md](02_provision.md) §1 step 5, then give it hsdis and check
it as in §2:

```bash
cp ~/.sdkman/candidates/java/<old>-tem/lib/hsdis-amd64.so \
   ~/.sdkman/candidates/java/<version>-tem/lib/
sdk uninstall java <old>-tem          # optional; keep it to re-measure old baselines
```

Temurin updates ship quarterly (January, April, July, October). On a nightly box the
default JDK is part of the machine epoch, so a new default starts new series.

## async-profiler

Bump `async_profiler_version` in `ansible/roles/base/defaults/main.yml` and re-run
`ansible-playbook -i hosts.homelab homelab.yml` ([02_provision.md](02_provision.md)). The new version installs next to
the old one under `/opt`; update the `libPath` in profiler invocations.

## Firmware

Where the vendor publishes to LVFS:

```bash
sudo fwupdmgr refresh && sudo fwupdmgr get-updates
sudo fwupdmgr update
```

Otherwise with the board's own updater (ASUS: EZ Flash in firmware setup). An update
can reset the settings the box's page lists and change the power limit: check the
settings, then calibrate and verify again ([03_benchmark.md](03_benchmark.md#calibrated-clock)).

## Fan curve

A box whose `ansible/host_vars/<box>.yml` sets `fan_curve` gets that curve written to its
board's fan chip at every boot by the `fan-curve` service (`base` play of `homelab.yml`),
replacing the curve the BIOS set. The service loads the chip's driver, writes the five
points and the hysteresis to each listed output, and restarts the output's automatic mode,
which the chip needs before it follows new points; the fans run at full speed for a moment.
It leaves the step times as the BIOS set them: the driver writes no value below 400 ms, and
with one the chip's output stopped following the curve. The points are on the scale of the
chip's own CPU temperature input, which need not equal Tctl; the box's page gives the offset.
`systemctl status fan-curve` shows what it set, or why it failed. The dashboard
([06_dashboard.md](06_dashboard.md)) shows the fans and their outputs against Tctl.

## Fedora release upgrades

Each Fedora release is supported until about a month after the release two
versions later ships, so one release can be skipped but not two. Upgrade from a
fully updated system:

```bash
sudo dnf upgrade --refresh
sudo dnf system-upgrade download --releasever=<next>
sudo dnf offline reboot
```

Re-run `ansible-playbook -i hosts.homelab homelab.yml --limit <box>` afterwards, and
calibrate and verify again.

## Automatic updates (optional)

```bash
sudo dnf install dnf5-plugin-automatic
sudo systemctl enable --now dnf5-automatic.timer
```

Configure `/etc/dnf/automatic.conf` to download only (`apply_updates = no`) and
never reboot, so an unattended kernel update cannot reboot the box mid-series.
`profiling-setup apply` ([03_benchmark.md](03_benchmark.md)) stops this timer for the duration of a session.
