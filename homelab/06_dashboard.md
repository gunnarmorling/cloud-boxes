# Dashboard — Live sensors of a homelab box

Covers the web page of a box in the `box_dashboard` group: CPU temperature, load, clock,
package power, fan speeds and fan outputs, one sample a second, the last 15 minutes.

## Setup

The `box_dashboard` role ([02_provision.md](02_provision.md) §1) installs
`/usr/local/bin/box-dashboard`, a Python program on the standard library alone, as the
service `box-dashboard`, and opens its port (9951, `box_dashboard_port`) in the firewall.
Per box, in the committed `ansible/host_vars/<box>.yml` (`ryzen-9950x`'s is an example):

- `box_dashboard_modules`: sensor drivers to load at boot. A Nuvoton fan chip, as on
  `ryzen-9950x`, needs `nct6775`, which Fedora does not load by itself.
- `box_dashboard_config`: the fans and fan outputs to show, with labels. Without it the
  page shows every fan spinning at start-up and every fan output, under the driver's names.

## Use

The service is installed but neither enabled nor started, so it samples only while someone
uses it. Start it, then open `http://<box>:9951/`; stop it when done (a reboot stops it too):

```bash
ssh <box> sudo systemctl start box-dashboard
ssh <box> sudo systemctl stop box-dashboard
```

The page holds only what was sampled since the start. The range buttons show the last 2, 5 or 15 minutes; a pointer
over any chart shows the values of that second in every chart's legend. "Download CSV"
saves the buffered samples. `/history` serves them as JSON, `/events` streams new ones.

## What it reads, and what that costs

| Chart | Source |
| --- | --- |
| Temperature | `Tctl` of `k10temp` (`Package id 0` of `coretemp` on Intel), its 60 s average computed in the page, `CPUTIN` and `SYSTIN` of the fan chip |
| CPU busy | `/proc/stat` |
| Clock | `scaling_cur_freq` of every CPU, average and highest |
| Power | the package's RAPL energy counter (`intel-rapl:0`), root-readable only |
| Fan speed, fan output | `fanN_input` and `pwmN` of the fan chip |

A sample reads about 50 files kept open and takes about 1 ms of CPU time on
`ryzen-9950x`. The service runs under a dynamic user whose one privilege,
`CAP_DAC_READ_SEARCH`, lets it read the energy counter.

On AMD the RAPL `core` zone reads the energy of the core the read runs on, not of all
cores, so the page shows package power only.

## Benchmarks

While `profiling-setup` has the box in profiling mode (`/run/profiling-setup.state`
exists), the dashboard samples nothing and checks every 5 s for the mode's end; the page
says so. The nightly job and `profiling-setup pin` sessions therefore run without its
wake-ups. It cannot tell a benchmark run from any other pinned session, so it pauses for those
too. `profiling-setup calibrate` runs outside profiling mode and is sampled.
