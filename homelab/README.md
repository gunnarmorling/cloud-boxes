# Homelab boxes

Covers the homelab boxes: installed by hand with Fedora Server, and provisioned by the
same Ansible playbooks from one inventory (`ansible/hosts.homelab`). Every box gets the
base tooling; the inventory groups it is listed in give it its purposes
([02_provision.md](02_provision.md) §1): `benchmarking` for benchmarks and profiling,
`hardwood_nightly` for Hardwood's nightly regression job, `hardwood_builds` for builds of
Hardwood pushed from the dev container, `box_dashboard` for a page of live sensors,
`docker` for Docker.

| File | Covers | When |
| --- | --- | --- |
| [01_install.md](01_install.md) | ISO, firmware, Fedora install, SSH key — at the console | Once per box, or to rebuild one |
| [02_provision.md](02_provision.md) | Inventory and purpose groups, the playbooks, JDK, hsdis | After install; after each Fedora release upgrade; when a box's purposes change |
| [03_benchmark.md](03_benchmark.md) | Benchmarking boxes: `profiling-setup`, calibration, the nightly regression job | Every benchmark session |
| [04_maintain.md](04_maintain.md) | Packages and kernel, JDK and hsdis, async-profiler, firmware, release upgrades | Routinely; on a benchmarking box between measurement series |
| [05_builds.md](05_builds.md) | Builds of Hardwood pushed to a box: `hw-build`, Podman for the integration tests | Instead of building in the dev container |
| [06_dashboard.md](06_dashboard.md) | A web page of a box's live sensors: temperatures, clock, power, fans | Watching a box's cooling or load |

| Box | Purposes | Page |
| --- | --- | --- |
| `n300` | `benchmarking`, `hardwood_nightly` | [n300/README.md](../n300/README.md) |
| `ryzen-9950x` | `benchmarking`, `hardwood_nightly`, `hardwood_builds`, `box_dashboard` | [ryzen-9950x/README.md](../ryzen-9950x/README.md) |

## Adding a box

1. **Install** Fedora Server ([01_install.md](01_install.md)), with a key `~/.ssh/<box>`
   and an alias `Host <box>`.
2. **Provision** it ([02_provision.md](02_provision.md) §1): its line in
   `ansible/hosts.homelab` and the groups of its purposes, the two playbooks with
   `--limit <box>`, the alias switched to `build`, and a JDK as SDKMan's default.
3. **Calibrate and verify** a benchmarking box's clock on the idle box
   ([03_benchmark.md](03_benchmark.md#calibrated-clock)).
4. **Give it a page**, `<box>/README.md` at the repo root like
   [n300/README.md](../n300/README.md): its hardware, firmware keys, settings and
   quirks, and on a benchmarking box its clock defaults and calibration. Add it to
   the table above.
5. **Give Claude Code access** (optional): a key pair of its own, kept in the dev
   container's `/workspace/_tmp/<box>-claude` (the hardwood repository's
   `.gitignore` excludes `_tmp/`). Claude generates it with
   `ssh-keygen -t ed25519 -N '' -C claude@<box> -f /workspace/_tmp/<box>-claude`;
   the public half goes into `build`'s authorized keys, from the Mac:

   ```bash
   ssh <box> 'cat >> ~/.ssh/authorized_keys' < ~/Development/hardwood/_tmp/<box>-claude.pub
   ```

   Claude reaches the box as `build@<box>`, so `<box>` has to resolve from the
   container (`getent hosts <box>`).

   The key has `build`'s rights, passwordless `sudo` included; deleting its line
   revokes it, and the playbooks leave it alone.

## Adding a nightly box

A box in `hardwood_nightly` runs the job under its name in
[hardwood-benchmark-results](https://github.com/hardwood-hq/hardwood-benchmark-results):
its inventory name unless `hardwood_nightly_machine` sets another, which must not be a
directory there yet (lower-case letters, digits and dashes). Its timer is enabled once
the box is provisioned; until the steps below are done, its nights skip or fail.

1. **Inventory.** List it in `[hardwood_nightly]` with `hardwood_nightly_args=--no-alert`,
   run `homelab.yml --limit <box>`, and make its SDKMan default a JDK 25. Its
   calibration (step 3 above) has to be saved: without one, every night skips.
2. **Tokens.** Put two fine-grained GitHub tokens on the box as `build`, mode 600, one
   pair per box so either can be revoked alone. Their owner must be in the
   [hardwood-benchmark-result-reporters](https://github.com/orgs/hardwood-hq/teams/hardwood-benchmark-result-reporters)
   team; their resource owner is hardwood-hq:

   | File | Permission |
   | --- | --- |
   | `~/nightly/token-results` | Contents read and write on hardwood-benchmark-results only |
   | `~/nightly/token-issues` | Issues read and write on hardwood only |

3. **Dry run** before the first night, as `build`, in a control group of its own as the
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
4. **Alerts.** Drop `--no-alert` from its inventory line and re-run `homelab.yml --limit <box>`
   once a week of nights shows the noise.

The first nights work through the release backfill after their own run, until 180
minutes after the start (`NIGHTLY_DEADLINE_MIN`); the box should be free from 03:00
its local time for that long. The history page lists the box from its first push.
