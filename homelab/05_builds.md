# Hardwood builds — Builds on a homelab box

Covers building Hardwood on a box in the `hardwood_builds` group instead of in the dev
container: work is pushed to a branch of the box's clone and built there by `hw-build`,
integration tests included. Claude sessions do this through the skill in
[builds-skill/](builds-skill/SKILL.md).

On `ryzen-9950x` a `./mvnw verify` takes about 60 s, push included, against about 90 s in
the dev container; with `-DskipITs` about 53 s against 84 s (2026-12-01, `main` at
0aa8440, warm caches). More test forks (`-DforkCount=8` or `12`) do not shorten it.

## Setup

The `hardwood_builds` role ([02_provision.md](02_provision.md) §1) gives the box Podman,
whose socket starts on first use, the clone `~/projects/hardwood` and
`/usr/local/bin/hw-build`.

[Compilateral](https://github.com/moditect/compilateral), which the skill adds to builds while
iterating, has no releases and is installed by hand, once per box and again after a change to it. From its
checkout:

```bash
tar cz --exclude=.git --exclude=target . | ssh build@<box> 'mkdir ~/scratch/compilateral-install && cd ~/scratch/compilateral-install && tar xz &&
  bench-lease run --shared -- ./mvnw -B -ntp install && rm -rf ~/scratch/compilateral-install'
```

## Building

```bash
builds-skill/scripts/push-tree build@<box> <key> <name>   # the working tree, as a commit, to branch <name>
ssh <box> hw-build start <name> verify           # Maven's arguments; prints the build's log
ssh <box> hw-build follow <log>                  # a line per built module, errors; ends with the build
ssh <box> hw-build wait <log>                    # waits up to 30 s; "EXIT <status> <seconds>s" once done
```

`push-tree` commits the working tree, uncommitted and untracked files included, on top of
`HEAD` in a scratch index, so the checkout's index and files stay as they are. A plain
`git push -f build@<box>:projects/hardwood HEAD:refs/heads/<name>` builds committed
work only. `hw-build` checks branch `<name>` out into the worktree `~/builds/<name>`, which
keeps its `target/` for the next build of that name: builds of one name queue, different
names build side by side.

Each build runs as a transient unit of `build`'s user manager, so it outlives the session
that started it: a caller polls with `wait`, or follows with `follow`, whose session ends
with the build's unit. A build
ends after 300 s with status 124. The log is
`~/scratch/builds/hw-build-<name>-<date>-<time>.log`.

Integration tests reach s3proxy through Testcontainers on rootless Podman:
`~/.testcontainers.properties` points Testcontainers at Podman's socket, for every build as
`build`, also one started by hand. `build`'s containers run without SELinux
labels (`~/.config/containers/containers.conf`), so the s3proxy container can read the
data directory Testcontainers bind-mounts into it. Ryuk, Testcontainers' reaper container,
removes a test JVM's containers about 10 s after the JVM has ended.

## The nightly job

A JVM on the box at 03:00 makes the nightly job skip the night, and one during the night
voids it; an s3proxy container is such a JVM, and a build spoils any other measurement in the
same way. A build therefore holds the box's lease shared
([03_benchmark.md](03_benchmark.md#the-measurement-lease)): `hw-build start` refuses while a
measurement holds it, and no measurement starts while a build runs. It also refuses within 20 minutes of the nightly
timer's next start, and while `profiling-setup` holds a pin or `apply`.
