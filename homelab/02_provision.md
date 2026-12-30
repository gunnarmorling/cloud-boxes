# Homelab box — Provisioning

Brings a freshly installed box ([01_install.md](01_install.md)) to its working state with
the repo's Ansible setup, and adds hsdis. Idempotent: re-run it after a Fedora
release upgrade ([04_maintain.md](04_maintain.md)) or to deploy a changed role.

---

## 1. Ansible

Run from the repo on the Mac, with ansible-core 2.22 or later (Homebrew's `ansible`
15): an older one runs no module on Fedora 45's Python 3.15 and fails on the first
task with `module 'dataclasses' has no attribute '_is_type'`.

Unlike a Hetzner/AWS box, a homelab box was installed by hand: it has a personal
admin user from the installer instead of `build`, listens on port 22 on the LAN, and
its only SSH hardening is password login off, set by the bootstrap playbook. It has
its own playbooks and inventory: `ansible/group_vars/homelab.yml` (committed: port
22, the key path `~/.ssh/<box>`) and the gitignored `ansible/hosts.homelab`, one line
per box. `<box>` is the box's inventory name, also its SSH alias and key name and,
by default, its name in hardwood-benchmark-results.

1. **Add the box to the inventory.** Create the inventory once:

   ```bash
   cp ansible/hosts.homelab.example ansible/hosts.homelab
   ```

   and give the box a line in the `[homelab]` group with its name, `ansible_host`
   (the LAN IP) and `admin_user` (your admin user from [01_install.md](01_install.md)
   §5). Then list it in the groups of its purposes (step 3);
   `hosts.homelab.example` shows the layout and the optional per-box values.

2. **Bootstrap the `build` user** (the cloud-init equivalent — once per box). This
   connects as your admin user and creates the uniform `build` user with the
   box's key and passwordless sudo, turns off SSH password login, sets the host name
   to the box's name, and grows the root volume over the whole disk:

   ```bash
   cd ansible
   ansible-playbook -i hosts.homelab homelab-bootstrap.yml -K --limit <box>
   ```

   The `-K` prompts for your admin user's sudo password (Fedora's default
   `wheel` rule requires one). After this, `build` has NOPASSWD sudo.

3. **Provision** as `build` — no `-K` needed, and safe to re-run (without
   `--limit` it provisions every box):

   ```bash
   ansible-playbook -i hosts.homelab homelab.yml --limit <box>
   ```

   Every box gets the same base tooling as the cloud boxes (Git, SDKMan,
   async-profiler, …). The groups it is listed in add:

   | Group | Roles | Installs |
   | --- | --- | --- |
   | `benchmarking` | `bench_tools`, `bench_host` | `perf` (JMH perf* profilers), `kernel-tools` (cpupower + turbostat), `stress-ng`, `capstone-devel` (for hsdis, §2), the C toolchain GraalVM's native-image links with (`gcc`, `glibc-devel`, `zlib-ng-compat-devel`, `libstdc++-devel`, `libstdc++-static`), the DuckDB CLI under `/opt/duckdb-<version>`, `/usr/local/sbin/profiling-setup` and `/usr/local/bin/bench-lease` ([03_benchmark.md](03_benchmark.md)); the hardware clock in UTC and the time synchronised by `chronyd`; the box's `bench_kernel_args`, from its next boot |
   | `hardwood_nightly` (implies `benchmarking`) | `hardwood_nightly` | the timer of Hardwood's nightly regression run under the box's name ([03_benchmark.md](03_benchmark.md#nightly-regression-run)) |
   | `hardwood_builds` | `hardwood_builds` | Podman, the clone `~/projects/hardwood` that takes pushes, and `hw-build` ([05_builds.md](05_builds.md)) |
   | `docker` | `docker` | Docker. Not for a box in `benchmarking`: its always-on daemon works against the quiet measurement environment a benchmarking box needs, and the playbook fails on a box in both. |

   A new purpose is a new group with its own play in `homelab.yml`.

4. **Switch the `ssh <box>` alias to `build`** — set `User build` in the
   `Host <box>` block from [01_install.md](01_install.md) §6. All following steps run as `build`.

5. **Install a JDK** with SDKMan — there's no Fedora JDK on the box. The nightly job
   needs a JDK 25 as the default:

   ```bash
   sdk list java | grep tem              # latest Temurin build of the current LTS
   sdk install java <version>-tem        # answer Y to make it the default
   ```

---

## 2. hsdis (so PrintAssembly works)

Build against your installed JDK version (Capstone backend = least painful).

```bash
git clone https://github.com/openjdk/jdk.git && cd jdk
git checkout jdk-<your-version>          # match `java -version`
bash configure --with-hsdis=capstone --enable-hsdis-bundling
make build-hsdis
cp build/*/jdk/lib/hsdis-amd64.so "$(dirname $(readlink -f $(which java)))/../lib/"
```

Verify — a non-zero count of disassembled instructions, not a load warning:

```bash
java -XX:+UnlockDiagnosticVMOptions -XX:+PrintAssembly -Xcomp \
     -XX:CompileOnly=java.lang.String::hashCode -version 2>&1 | grep -cE '^\s+0x[0-9a-f]+:'
```

hsdis goes into that JDK's `lib/`, so every SDKMan JDK needs its own copy ([04_maintain.md](04_maintain.md)).
The binary is not tied to a JDK update release: the one built for 25 GA loads in
25.0.4.

async-profiler is installed by the `base` role (§1) under
`/opt/async-profiler-<version>-linux-x64` (version: `async_profiler_version` in
`ansible/roles/base/defaults/main.yml`).
