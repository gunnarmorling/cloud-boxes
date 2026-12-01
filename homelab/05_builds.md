# Hardwood builds — Builds on a homelab box

Covers building Hardwood on a box in the `hardwood_builds` group instead of in the dev
container: work is pushed to the box's clone and built there by `hw-build`, integration
tests included.

On `ryzen-9950x` a `./mvnw verify` takes about 60 s, push included, against about 90 s in
the dev container; with `-DskipITs` about 53 s against 84 s (2026-12-01, `main` at
0aa8440, warm caches). More test forks (`-DforkCount=8` or `12`) do not shorten it.

## Setup

The `hardwood_builds` role ([02_provision.md](02_provision.md) §1) gives the box Podman,
whose socket starts on first use, the clone `~/projects/hardwood`, which takes pushes into
its checked-out branch, and `/usr/local/bin/hw-build`. In the checkout that builds are
pushed from, once:

```bash
git remote add <box> build@<box address>:projects/hardwood
```

## Building

```bash
git push -f <box> HEAD:main                      # what to build; only committed work transfers
ssh <box> hw-build start verify                  # Maven's arguments; prints the build's log
ssh <box> hw-build wait <log>                    # waits up to 30 s; "EXIT <status> <seconds>s" once done
```

Each build runs as a transient unit of `build`'s user manager, so it outlives the session
that started it, and a caller polls with `wait` instead of holding a session open. The log
is `~/scratch/builds/hw-build-<date>-<time>.log`.

Integration tests reach s3proxy through Testcontainers on rootless Podman
(`DOCKER_HOST` is Podman's socket, Ryuk is off). `build`'s containers run without SELinux
labels (`~/.config/containers/containers.conf`), so the s3proxy container can read the
data directory Testcontainers bind-mounts into it. At its end a build removes the
containers Testcontainers left behind.

## The nightly job

A JVM on the box at 03:00 makes the nightly job skip the night, and one during the night
voids it; an s3proxy container is such a JVM. `hw-build start` therefore refuses while the
nightly job holds its lock, within 20 minutes of the timer's next start, and while
`profiling-setup` holds a pin or `apply`; every build removes its containers when it ends.
