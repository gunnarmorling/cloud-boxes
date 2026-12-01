# Homelab boxes

Covers the homelab boxes: installed by hand with Fedora Server, and provisioned by the
same Ansible playbooks from one inventory (`ansible/hosts.homelab`). Every box gets the
base tooling; the inventory groups it is listed in give it its purposes
([provision.md](provision.md) §1): `benchmarking` for benchmarks and profiling,
`hardwood_nightly` for Hardwood's nightly regression job, `docker` for Docker.

| File | Covers | When |
| --- | --- | --- |
| [install.md](install.md) | ISO, firmware, Fedora install, SSH key — manual, at the console | Once per box, or to rebuild one |
| [provision.md](provision.md) | Inventory and purpose groups, Ansible (`build` user, tooling), JDK, hsdis | After install; after each Fedora release upgrade; when a box's purposes change |
| [maintain.md](maintain.md) | dnf/kernel/reboot, JDK + hsdis, async-profiler, firmware, release upgrades | Routinely; on a benchmarking box between measurement series |
| [benchmark.md](benchmark.md) | Benchmarking boxes: `profiling-setup`, the clock calibration, the nightly regression job | Every benchmark session |

| Box | Purposes | Page |
| --- | --- | --- |
| `n300` | `benchmarking`, `hardwood_nightly` | [n300/README.md](../n300/README.md) |
| `ryzen-9950x` | `benchmarking` | [ryzen-9950x/README.md](../ryzen-9950x/README.md) |

## Adding a box

1. **Install** Fedora Server ([install.md](install.md)), with a key `~/.ssh/<box>`
   and an alias `Host <box>`.
2. **Provision** it ([provision.md](provision.md) §1): a line in the `[homelab]`
   group of `ansible/hosts.homelab`, the box's name in the groups of its purposes,
   the bootstrap and provisioning playbooks with `--limit <box>`, the alias switched
   to `build`, and a JDK as SDKMan's default.
3. **Give it a page**, `<box>/README.md` at the repo root like
   [n300/README.md](../n300/README.md): its firmware keys and quirks and its hardware,
   and on a benchmarking box its clock defaults and calibration. Add it to the table above.

A benchmarking box is also calibrated once, on the idle box:
`sudo profiling-setup calibrate 90 --save` ([benchmark.md](benchmark.md#calibrated-clock)).

## Adding a nightly box

A box in `hardwood_nightly` runs the job under its name in
[hardwood-benchmark-results](https://github.com/hardwood-hq/hardwood-benchmark-results):
its inventory name unless `hardwood_nightly_machine` sets another, which must not be a
directory there yet (lower-case letters, digits and dashes). Its timer is enabled once
the box is provisioned; until the steps below are done, its nights skip or fail.

1. **Inventory.** List it in `[hardwood_nightly]` with `hardwood_nightly_args=--no-alert`,
   and make its SDKMan default a JDK 25.
2. **Calibrate** the clock ([benchmark.md](benchmark.md#calibrated-clock)). Until then
   every night skips.
3. **Tokens.** Put two fine-grained GitHub tokens on the box as `build`, mode 600, one
   pair per box so either can be revoked alone. Their owner must be in the
   [hardwood-benchmark-result-reporters](https://github.com/orgs/hardwood-hq/teams/hardwood-benchmark-result-reporters)
   team; their resource owner is hardwood-hq:

   | File | Permission |
   | --- | --- |
   | `~/nightly/token-results` | Contents read and write on hardwood-benchmark-results only |
   | `~/nightly/token-issues` | Issues read and write on hardwood only |

4. **Dry run** before the first night, as `build`, in a control group of its own as the
   timer's runs have, and limited to the night's own run:

   ```bash
   git clone https://github.com/hardwood-hq/hardwood-benchmarks.git ~/nightly/hardwood-benchmarks
   sudo systemd-run --unit=hardwood-nightly-try --uid=build --setenv=NIGHTLY_DEADLINE_MIN=0 \
     /bin/bash -lc '~/nightly/hardwood-benchmarks/nightly.sh --no-push --no-alert'
   journalctl -fu hardwood-nightly-try
   ```

   `~/nightly/runs/<date>-<time>/nightly.log` says whether the clock was pinned and what
   the night recorded. Delete `~/nightly/queue` afterwards: the dry run queued the
   backfill of every release, which the first real night queues again.
5. **Alerts.** Drop `--no-alert` from its inventory line and re-run `homelab.yml --limit <box>`
   once a week of nights shows the noise.

The first nights work through the release backfill after their own run, until 180
minutes after the start (`NIGHTLY_DEADLINE_MIN`); the box should be free from 03:00
its local time for that long. The history page lists the box from its first push.
