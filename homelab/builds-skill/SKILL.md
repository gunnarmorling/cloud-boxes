---
name: hardwood-homelab-build
description: >-
  Build and test Hardwood (./mvnw verify, with or without -DskipITs, or any other Maven
  goal) on a homelab build box instead of in the dev container: about a third faster, and
  the integration tests run there with Testcontainers on Podman. Use whenever a Hardwood
  build or test run is due, whether the user asks for it ("build", "run the tests", "run
  verify", "does it compile") or the workflow calls for one; fall back to ./mvnw in the
  container only when the box refuses or can't be reached. Not for benchmarks or
  profiling, and not for build timings meant to describe the container.
---

# Hardwood builds on a homelab box

The working tree, uncommitted changes and untracked files included, is pushed as a snapshot
commit to a branch of the box's clone, built there in a worktree of its own by `hw-build`,
and followed through its log. Background: `homelab/05_builds.md` in this repo.

## The box

A box of the `[hardwood_builds]` group in
`/workspace/_tmp/cloud-boxes/ansible/hosts.homelab`, reached by its name: `build@<box>`,
key `/workspace/_tmp/<box>-claude` (`chmod 600`; absent → ask the user). Today:
`ryzen-9950x`. Use the name, never an address: committed files carry no addresses. A name
that doesn't resolve → ask the user.
A fresh container has no `known_hosts`: `push-tree` accepts a first host key, and `$SSH`
below does too (`accept-new` still refuses a changed key).

## A build

```bash
BOX=build@ryzen-9950x; KEY=/workspace/_tmp/ryzen-9950x-claude
SSH="ssh -i $KEY -o IdentitiesOnly=yes -o BatchMode=yes -o StrictHostKeyChecking=accept-new $BOX"
NAME=$(basename "$(git rev-parse --show-toplevel)")        # one name per checkout or worktree
<skill dir>/scripts/push-tree "$BOX" "$KEY" "$NAME"         # from the checkout to build
OWNER="claude:$CLAUDE_CODE_SESSION_ID:$NAME"                # names this session in `bench-lease holder`
LOG=$($SSH BENCH_LEASE_OWNER="$OWNER" hw-build start "$NAME" verify -DskipITs -DsplitCoreTests)   # Maven's arguments, as for ./mvnw
```

Then follow it with the Monitor tool, so the user sees its progress in the chat: command
`$SSH hw-build follow $LOG 2>&1` (the full ssh command, with `$LOG` filled in), timeout
420000 ms. Each built module and each `[ERROR]` line arrives as an event; the
monitor ends with the build's `EXIT <status> <secs>s` line and the build's status. Without the Monitor tool, poll
with `$SSH hw-build wait "$LOG" 120` until it prints the `EXIT` line.

- **Name:** the checkout's directory name. Its worktree `~/builds/<name>` on the box keeps
  `target/`, so the next build of that name is incremental; builds of one name queue,
  different names build side by side.
- **Which build:** the CLAUDE.md rules apply unchanged: `-DskipITs` while iterating, full
  `verify` before pushing and for changes the integration tests cover.
- **`-DsplitCoreTests`:** add it to every build of the whole reactor that runs tests, with or
  without `-DskipITs`. It runs core's tests next to the other modules rather than before them
  (a full `clean verify` takes 37 s instead of 51 s); their reports are then under
  `core-tests/target/`. Leave it out with `-pl core` and `-Pzero-threads`, which would
  silently run no core tests, or no zero-threads run. A branch without the `core-tests`
  module ignores it.
- **Compilateral:** add `$CP` to `-Dquick` and `-DskipITs` builds. It compiles `core` with several
  javac instances at once, which saves about 2 s when `core` is recompiled:
  `CP=-Dmaven.ext.class.path=/home/build/.m2/repository/org/moditect/compilateral/compilateral-extension/0.1-SNAPSHOT/compilateral-extension-0.1-SNAPSHOT.jar`.
  Leave it out of the full `verify` before a push, which checks the change with plain javac.
  A compile error or a test failure you can't explain: repeat the build with `clean` and without
  `$CP` before looking for its cause.
- **Failures:** read the log over SSH, narrowed: `$SSH "grep -nE 'ERROR|FAIL|Tests run:.*Fail' $LOG | head -40"`,
  then the surefire report under `~/builds/<name>/<module>/target/surefire-reports/`.
  Build output stays on the box; artifacts the container needs (a CLI jar, JMH results)
  are copied back with `scp`.
- **Timeout:** a build ends after 300 s with `EXIT 124`: treat it as a hang, as the 180 s
  rule of CLAUDE.md does.
- One SSH call per step, never an interactive shell, never `pkill -f` on the box.

## When to build in the container instead

- `hw-build start` refuses (exits 1 with a reason) while a measurement holds the box's
  lease (the nightly run, a quick-vs-nightly run, any `bench-lease run`), within 20 minutes of the
  nightly start (03:00 Berlin) and while `profiling-setup` holds a pin. Don't work around it: build in the container and say so.
- The box doesn't answer (powered off, network): build in the container and say so.
- Timing the build or the test suite for the container's sake.

## The box is shared

The box also runs the nightly benchmarks and other sessions' builds and benchmarks. Only
`hw-build` starts JVMs there for builds: never run `./mvnw` on the box directly, since a JVM
outside its guards voids a night. Clean up only what is yours: `~/builds/<name>` and its
branch can go once the checkout they belong to is gone
(`$SSH "git -C ~/projects/hardwood worktree remove --force ~/builds/<name> && git -C ~/projects/hardwood branch -D <name>"`).
