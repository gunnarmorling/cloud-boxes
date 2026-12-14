---
name: homelab-profiling
description: >-
  Run JVM/Hardwood benchmarks and profiling on a homelab bare-metal box
  (ryzen-9950x by default, the N300 when named or for AVX2/E-core codegen):
  perfasm, perfnorm, async-profiler, JIT codegen inspection; or maintain one
  (dnf/kernel updates, JDK upgrades, reboots). Use whenever the user wants to
  profile, benchmark or update "the ryzen box", "the n300", "the profiling box"
  or "the bare-metal box", mentions perfasm/perfnorm/hsdis/async-profiler on real
  hardware, or asks to SSH in to run something. Covers access, the on-box layout,
  pushing local branches to the box's throwaway repo checkouts, and the rules for
  touching machine-wide state (clock pin, reboots) on a box other sessions share.
---

# Homelab profiling boxes

Two bare-metal boxes, both on Fedora with Temurin 25 via SDKMan. Use **`ryzen-9950x`**
unless the user names the N300 or the question is specifically about AVX2-only or
E-core codegen:

| Box | CPU | Pin | Use for | Facts |
| --- | --- | --- | --- | --- |
| `ryzen-9950x` (default) | Zen 5, 16 cores (SMT off when pinned), AVX-512, two DDR5 channels | 4.30 GHz | everything by default: JIT codegen, `perfasm`/`perfnorm`, AVX-512, multi-core scaling | [`ryzen-9950x/README.md`](../../ryzen-9950x/README.md) |
| `n300` | 8 Gracemont E-cores, no SMT, AVX2 only, single memory channel, PL1 7 W | 1.50 GHz | AVX2 codegen, small-core behaviour; never bandwidth or scaling questions | [`n300/README.md`](../../n300/README.md) |

Both run the nightly regression job, so each has its own nightly results to compare
against.

Read the matching file before acting; don't work from memory:

| Before you… | Read |
| --- | --- |
| run a profiler (`--prof perfnorm/perfasm/async/…`), inspect JIT output, or decide what bounds a benchmark | [`references/profiling.md`](references/profiling.md) |
| pick a benchmark or its flags | `~/projects/hardwood-benchmarks/README.md` and `./run-<bench>.sh --help` on the box |
| pin the clock or run `profiling-setup` | [`homelab/03_benchmark.md`](../03_benchmark.md) |
| update packages, reboot, or change the JDK | [`homelab/04_maintain.md`](../04_maintain.md) |
| reinstall or re-provision | [`homelab/01_install.md`](../01_install.md), [`homelab/02_provision.md`](../02_provision.md) |

Relative paths resolve inside the `cloud-boxes` repo this skill lives in
(`homelab/profiling-skill/`); each box's facts are in its own directory, the docs shared
by every homelab box under `homelab/`.

## Box state: `profiling-setup`

Installed on the box as `/usr/local/sbin/profiling-setup` (source:
`cloud-boxes/ansible/roles/bench_host/files/profiling-setup`, deployed by
`homelab.yml`). Every session runs that one copy against one saved state, so run it
by name — never a copy from a repo checkout.

- `profiling-setup status` — current clock, pin, saved calibration, profiling mode.
- `bench-lease run --pin -- <cmd>` — run a measurement on the box's saved calibration
  (the pin in the table above), holding the lease, and restore the clock afterwards. Add
  `sudo sysctl -w kernel.perf_event_paranoid=1` for perfasm.
- `sudo profiling-setup guard -- <cmd>` — was the run throttled?
- `sudo profiling-setup verify [secs]` — does the pin hold under all-core load (default 300 s)?
- `sudo profiling-setup restore` — revert a pin left behind (refuses while someone holds the lease).

Changing the script means editing it in `cloud-boxes` and deploying with Ansible
([`homelab/02_provision.md`](../02_provision.md)); the container has no Ansible of its own, so either the user
runs it from the Mac or a session installs `ansible-core` into a scratchpad venv. Don't
hot-patch `/usr/local/sbin` on the box.

## Access

- **Key:** `/workspace/_tmp/<box>-claude`, e.g. `/workspace/_tmp/ryzen-9950x-claude` (use
  the absolute path — the working dir drifts). `chmod 600` it first. If it isn't there,
  ask the user; don't guess.
- **Host:** `build@<box>`, by name; never write its address into a committed file. If the
  name doesn't resolve, ask the user. Port 22, passwordless sudo.
- **Host key:** a fresh container has no `known_hosts`. Pass
  `-o StrictHostKeyChecking=accept-new` on every SSH and git-over-SSH call: it accepts a
  first key and still refuses a changed one.
- **No interactive shells.** One command per SSH call. For anything long,
  `nohup … > ~/scratch/<log> 2>&1 < /dev/null &` on the box and poll the log.
- **Poll on a log marker** (`grep -q DONE`), never `pgrep -f "<pattern>"` over SSH:
  the pattern is in the polling shell's own argv, so it always matches.

## Decide every run — no long runs without a reason

Before launching anything, write down in chat the question the run answers, its
estimated duration (versions × rounds × contenders × (warmup + measurement) + build),
and why a shorter run would not answer it. Default budget: **≤3 min per run, ≤5 min
per experiment round**; anything longer is agreed with the user first.

- **Narrowest contender:** `run-<bench>.sh --include <method> --warmup N --meas 3
  --time 1 --no-pin`, not `run-regression.sh`. A regression profile runs every
  contender of a script (e.g. `binary` with `--profile nightly` also runs
  `hardwoodRowStrings`: ~160 s per run instead of ~25 s), and `--regression` forbids
  `--include`. `run-regression.sh` with rounds is for PR gates of scheduler/pipeline
  changes, not for investigation.
- **Fewest versions and rounds:** drop a version an earlier run already settled; start
  with 2 rounds and add rounds only for a close call.
- **One question per run:** classify with one `perfnorm` A/B first; profile (async,
  perfasm) only what that leaves open.
- **Check the first lines right after launch** and the per-run duration once the first
  run ends; if the projected total exceeds the estimate, kill and re-scope rather than
  wait it out.

## The box is shared — run measurements through `bench-lease run`

Other Claude sessions use this box too, often starting a run minutes after the
last check. **Every measurement** (JMH run, A/B, profiler run) is one
`bench-lease run [--pin] -- <cmd…>` command, which holds the box's measurement lease for its
whole length, refuses while anyone else measures or builds, and with `--pin` pins and
restores the clock ([`homelab/03_benchmark.md`](../../homelab/03_benchmark.md#the-measurement-lease)).
Put the build of what you measure and every step of an A/B into that one command (a
script under `~/scratch/<task>`), so nothing starts between them. Label every run with
`--owner claude:$CLAUDE_CODE_SESSION_ID:<task>`, expanded in the container (outside the remote
command's single quotes), so `bench-lease holder` names this session to whoever finds the run.
A long run goes under systemd, polled on a log marker:

```sh
ssh … 'sudo -n systemd-run --quiet --collect --uid=build --gid=build --unit=<task> /bin/bash -lc "bench-lease run --pin --owner claude:'"$CLAUDE_CODE_SESSION_ID"':<task> -- bash ~/scratch/<task>/run.sh > ~/scratch/<task>/run.log 2>&1; echo DONE \$? >> ~/scratch/<task>/run.log"'
```

A refusal names who holds the box: report it and stop, never work around it. Don't
start a JVM on the box outside `bench-lease run` or `hw-build`, and don't call
`profiling-setup pin/restore` by hand for a measurement.

Maintenance with machine-wide effect — `profiling-setup calibrate/verify`,
`dnf upgrade`, a reboot, switching the default JDK — must be **gated** in the same SSH
command on an idle check, so it aborts instead of printing a warning you read afterwards:

```sh
ssh … 'h=$(bench-lease holder); [ -n "$h" ] && { echo "LEASE $h"; exit 1; }; pgrep -x java >/dev/null && { echo BUSY; ps -eo pid,etime,args | grep [j]ava | cut -c1-200; exit 1; }; <action>'
```

Also look at `who` and recent mtimes in `~/scratch` before a reboot. An idle check
from earlier in the conversation is stale.

**The nightly regression run** (`hardwood-nightly.timer`, 03:00 Berlin time, up to three hours;
[`homelab/03_benchmark.md`](../../homelab/03_benchmark.md#nightly-regression-run)) holds the
lease (`~/nightly/lock`) while it runs: any JVM outside its own service voids that night's
results. `bench-lease run` stops a command 20 minutes before the night; never delete `~/nightly`.

- **Say in chat what you are about to set and why** before changing clock/governor
  state; the user must never reverse-engineer a clock change from a number.
- **Leave the box as you found it:** `bench-lease run --pin` restores the clock when its
  command ends; say what state you left.
- **Found a pin you didn't set?** `bench-lease run` refuses under it. Report it and ask — it may
  be a run in progress.
- `sudo sysctl -w kernel.perf_event_paranoid=1` (plus `kernel.kptr_restrict=0`)
  needs no ceremony: it touches no clock state and resets at boot.

## On-box layout (`~` = `/home/build`)

- `~/projects/hardwood`, `~/projects/hardwood-benchmarks` — **throwaway copies**
  of local work. Push over them freely; no backups or stashes.
- `~/bench-data/` — downloaded data cache (taxi, Overture).
- `~/scratch/` — all your scratch: scripts, logs, TSVs, profiler output dirs.
  **Never create files loose in `~`.** Clean up what you created when done and
  **only ever delete your own files** — `~` and `~/scratch` hold the user's and
  other sessions' outputs.

## Getting local code onto the box

Push straight into the box checkouts (once per box:
`git -C ~/projects/<repo> config receive.denyCurrentBranch updateInstead`):

```sh
git remote add ryzen "build@ryzen-9950x:projects/hardwood"      # or …/hardwood-benchmarks
GIT_SSH_COMMAND="ssh -i /workspace/_tmp/ryzen-9950x-claude -o StrictHostKeyChecking=accept-new" \
  git push -f ryzen <local-branch>:<box-branch>
```

Non-fast-forward is normal (the box may sit on a divergent line). `updateInstead`
refuses on a dirty tree — `git -C … reset --hard` there first. Only committed
work transfers. The benchmark harness resolves `hardwood-core` from the box
`~/.m2`, so after pushing `hardwood` run `./mvnw -q -pl core -am install
-DskipTests` there.

## Gotchas

- A new SDKMan JDK has no hsdis until it's copied in (`04_maintain.md`); `profiling-setup
  check` reports it.
- Builds of Hardwood itself go through the `hardwood-homelab-build` skill, which builds in
  `~/builds/<name>` and leaves `~/projects/hardwood` alone.
- A reboot resets `perf_event_paranoid` to 2 and clears any pin.
- Don't run updates or builds during someone's measurement.
