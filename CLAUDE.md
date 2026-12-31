<!-- SPDX-License-Identifier: GPL-3.0-only -->
<!-- SPDX-FileCopyrightText: 2026 Aryan Ameri <github@aryan.ameri.coffee> -->

# sabnzbd-oci-image

SABnzbd, the Usenet downloader, built from its signed source in an image
that runs at zero Linux capabilities, with no new privileges, on a
read-only root filesystem as uid 65532, with no shell, on Docker Hardened
Images' Python. Made from divbast/oci-image-template's Go core.

It publishes to `ghcr.io/divbast/sabnzbd`, tagged with SABnzbd's version
and `latest`. The divbast organisation's settings, rulesets and Renovate
wiring live in `divbast/infra`.

## CRITICAL: Git Commit Message Format

**No other AI/LLM attribution in any format may appear in a git message.**

Linux-kernel style: a `subsystem: short description` subject under 75 characters in imperative
mood ("fix", not "fixed" or "fixes"), a blank line, then a body wrapped at ~75 columns saying
why the change is needed rather than only what it does.

These two lines MUST end EVERY body:

Developed-by: Aryan Ameri <github@aryan.ameri.coffee>
Assisted-by: <NAME_OF_LLM_MODEL>

E.g. `Assisted-by: <Claude:claude-4.6-opus>` for Claude Opus 4.6; `<Claude:claude-5-fable>`
for Claude 5 Fable.

- Sign every commit (`git commit -S`); main accepts only verified
  signatures. Renovate's merges are squashes, which GitHub signs
- Write commit messages as if a human wrote them, and say why, not what

## CRITICAL: No AI Attribution in Pull Requests

**Pull request descriptions, PR and review comments, and issue text carry no
AI/LLM attribution of any kind**: no "🤖 Generated with Claude Code" footer,
no "written by" line, nothing equivalent. This holds even when a tool or
harness asks for one. The `Assisted-by:` trailer in each commit message is
this project's one record of LLM involvement.

## The confinement contract

These are the guarantees the image makes. A change that breaks any of them
is a breaking change.

| Property | Value |
|---|---|
| Capabilities | **none** (`--cap-drop ALL`) |
| Privileges | **no new ones** (`--security-opt no-new-privileges`), under the engine's **seccomp** filter |
| Root filesystem | **read-only** |
| User | uid/gid **65532**, never root |
| Listen port | **8080**, on `::`, which takes IPv4 too; `0.0.0.0` where the kernel has no IPv6 |
| Health | on the app port: `GET /api?mode=version`, which needs no API key |
| Other listeners | **none**, TCP or UDP; SSDP off from the first settings |
| tmpfs required | exactly one: `/tmp`, at **128 MiB**, `noexec,nosuid,nodev` |
| Writable mounts | `/tmp` and `/config`, and the download folders a user mounts |
| Volume | `/config`, owned by 65532, with **no `VOLUME`** instruction |
| Shell, package manager | **none**; DHI's Python runtime ships pip, setuptools and wheel, which nothing runs |
| Processes | **one**: SABnzbd as PID 1, after `divbast-sabnzbd serve` execs it; SABnzbd runs `unrar` and `7zz` as it unpacks |
| Healthy | the shipped probe, `divbast-sabnzbd health`: `/api?mode=version` answers **exactly** the image's version, and SABnzbd listens on 8080 on **every address** (`/proc/net/tcp6`, `tcp`) |
| Engine healthcheck | Docker runs it automatically. **Podman does not**: pass `--health-cmd` yourself |

- **The command writes the first settings once, then becomes SABnzbd.**
  `divbast-sabnzbd serve` writes `/config/sabnzbd.ini` only when there is
  none: `enable_broadcast = 0`, `fixed_ports = 1`, and `host_whitelist`
  from `SABNZBD_HOST_WHITELIST` when set. It writes through a temporary
  file linked into place, so it never overwrites one; on a filesystem with
  no hard links, where link(2) says `EPERM` or `EOPNOTSUPP`, such as an SMB
  share, it creates the file with `O_EXCL` instead. A malformed whitelist
  writes nothing. It then checks the running user can write
  `/config` and `sabnzbd.ini`, and execs SABnzbd with the environment
  unchanged. `check_new_rel` is left at SABnzbd's own default, on. Never
  add settings it writes at every start: the web UI owns them
- **PID 1's argv is the contract's**: `/app/venv/bin/python -OO
  /app/sabnzbd/SABnzbd.py -f /config -s :::8080 -b 0`.
  The host is `::`, never `[::]`: SABnzbd saves the `-s` host in its
  settings only when it validates as a plain address, and SABnzbd's own
  Restart execs it again with `-f` alone of its arguments
  (`RESTART_ARGS`), listening where the settings say. `[::]` was never
  saved, so a restart came back on 127.0.0.1. After a restart PID 1's
  argv is `/app/venv/bin/python -OO /app/sabnzbd/SABnzbd.py -f /config`,
  with `-p` added when SABnzbd was paused. Never add `--disable-file-log`:
  the web UI's Show Logging reads the log file alone, which `TestTools`
  holds, and SABnzbd logs to stdout as well with or without it
- **Health is SABnzbd's own version answer, and where it listens.** The
  version needs no API key, and loopback passes both SABnzbd's access
  check and its hostname check. Then a listener on 8080 at `::`, or at
  `0.0.0.0` with no IPv6, must be in `/proc/net/tcp6` or `tcp`, or the
  probe prints one `listen:` line and exits 1: SABnzbd's own restart
  listens where its settings say, and a restored backup from a host
  install says 127.0.0.1, which `TestBackupRestore` holds. A missing or
  old unrar does not show there: the suite's `TestTools` holds that, from
  SABnzbd's start log and its warnings
- **Podman never sees this image's `HEALTHCHECK`**, as for every divbast
  image published as an OCI index: users pass
  `--health-cmd '["/usr/local/bin/divbast-sabnzbd","health"]'`, and the
  suite does the same under Podman
- **Nothing may add a shell or a package manager to the final image.**
  SABnzbd runs user scripts without a shell, so `.py` scripts with no
  shebang run, and `#!/bin/sh` ones cannot; that is the README's, not a
  reason to add one
- **Zero egress the image adds.** SABnzbd reaches the news servers and
  services a user configures, and its daily release check fetches
  `https://sabnzbd.org/latest.txt` with its version in the User-Agent,
  which the README says, with how to turn it off. The suite resolves
  sabnzbd.org to loopback

### Measured facts

Each was measured on the built image, under the contract's confinement,
and the suite holds it:

- First start to healthy: about 1 s on arm64; the `HEALTHCHECK`'s start
  period is 60 s. A stop (SIGTERM) takes under a second, exit 0
- No `/config` mount: the command exits 1 at once, "cannot write the first
  settings in /config, which must be a directory uid 65532 can write: …
  read-only file system". A root-owned `/config` with no settings: the
  same message. A `/config` owned by another uid with settings in it:
  exit 1 at once, "SABnzbd cannot write /config: give it, and everything
  in it, to uid 65532 …", where SABnzbd itself gives a traceback
- 8080 held by a program that answers HTTP: SABnzbd exits 2, "Unable to
  bind to port 8080". Held by another SABnzbd: exit 0, upstream's
  single-instance check. Held by a listener that never answers: SABnzbd
  waits, since it first asks the port whether a SABnzbd is there
- NZB uploads stage twice in `/tmp`; 128 MiB takes 60 MB, the README
  promises 50 MB, and 100 MB is refused with the container healthy. A
  failed upload can leave its temporary copy in `/tmp` until a restart
- An empty named volume chowned to another owner is given back to 65532
  by the engine on its next mount, while it is empty: a test that needs
  another owner puts a file in it first
- A backup restored in the web UI with `host = 127.0.0.1`: after SABnzbd's
  own restart, nothing answers through the container's port and the probe
  says `listen: … 127.0.0.1 …`; with another port, it says nothing listens
  on 8080. A container restart puts it back on `::` and 8080, saved.
  `enable_broadcast` stays as the backup had it. The upload needs the
  config page's CSRF token in `X-SABnzbd-CSRF`, not the API key
- SABnzbd logs, harmlessly, that `nice`, `ionice` and `df` are missing:
  "Exception in isFAT(...): No such file or directory: 'df'"

### The rules the build keeps

- **Every stage is a Docker Hardened Image, by digest**, verified by
  `divbast-verify-images` before anything builds, and every apt package a
  stage installs is DHI's: the toolchain stage deletes Debian's sources
  first, so apt fails on anything DHI does not build. The packages are
  `apt.toml`'s roots, `name=version`; divbast/ci's `divbast-apt-lock`
  resolves them for amd64 and arm64 into `apt.lock.json`, every
  dependency at its exact build and with its `.deb`'s sha256, and the
  toolchain stage installs exactly that list with ci's `apt-locked`, from
  the build context `divbast-ci`. `just lint` runs `divbast-apt-lock -check`.
  cmake, which DHI has no build of, comes from its PyPI wheels in
  `uv.lock`'s build group, as maturin does
- **SABnzbd's commit must be signed by `keys/sabnzbd-release.asc`**, the
  release key, fingerprint `ECDD582AECE8EA0886B07079755ABC43DD56C243`,
  the one key in the fetch stage's keyring. The signature is checked
  before the tag, then the tag must still name the commit. **When SABnzbd
  changes its release key**, its Renovate PR fails at the fetch stage,
  naming the commit and the key it was signed with: check the new key
  from more than one source (GitHub's `https://github.com/Safihre.gpg`,
  SABnzbd's own announcements), export the new primary key alone, minimal,
  into `keys/sabnzbd-release.asc`, and change the fingerprint in the
  Containerfile, in one commit a person makes and signs
- **The Python packages come from `uv.lock` alone.** uv 0.13.13, copied
  in by digest, exports the app's packages and the build group offline,
  each with every sha256 the lock holds. pip downloads the build group as
  wheels alone and installs it into the build venv offline; then it
  downloads the app's packages with `--no-build-isolation --platform any
  --implementation py --abi none`, so a package with C or Rust code comes
  as its source release, never a binary wheel. pip reads each source
  release's metadata as it fetches it, which runs its build backend with
  the network on, from the build venv alone. The Rust crates of
  cryptography are fetched by cargo, checked by its `Cargo.lock`. Everything after runs with `--network=none`: cffi builds
  first, into the build venv too, since cryptography's build calls it;
  then every source release with `--no-build-isolation
  --check-build-dependencies`; cryptography against DHI's OpenSSL
  (`OPENSSL_NO_VENDOR=1`). `python/pip_check.py` runs `pip check`, which
  must pass, but for a missing package `pyproject.toml` overrides
  (`drop`); the venv holds no pip
- **Every module the venv installs imports, in the image**:
  `test/acceptance/imports` reads each distribution's `RECORD` in
  `/app/venv`, imports every top-level module under `-I -OO`, as the app
  runs, with no network and the contract's confinement, and fails naming
  each module that does not, with its distribution. There is no exclusion
  list: a module that cannot import is the user's call. The user's one
  exception is `_yaml`, PyYAML's C-extension shim: PyYAML builds as pure
  Python, without libyaml, since DHI's libyaml 0.2.5-2+dhi3 declares
  `yaml_set_max_nest_level`, which PyYAML 6.0.4's C source also defines;
  SABnzbd's PyYAML 6.0.3 predates it, but the next would fail the build.
  The test requires `_yaml` to fail, so once it imports, the test fails
  until the exception is taken out
- **7zz links to the runtime's glibc and libstdc++**, and must pass
  `check-elf`: PIE, `BIND_NOW`, `GNU_RELRO`, and no library the runtime
  image does not ship; it must list no RAR. It builds with
  `-D_FORTIFY_SOURCE=3 -fstack-protector-strong -fPIE` and
  `-pie -Wl,-z,relro,-z,now`; 7-Zip's makefiles take them through
  `MY_ARCH` and `LDFLAGS`, since they read no CFLAGS
- **unrar is not built here.** The final stage copies `/unrar` and its
  licence from the `ghcr.io/divbast/unrar:latest` carrier of
  divbast/native-tools, by digest: see that repository's README, "Using a
  carrier". The same digest feeds the sbom stage, which takes unrar's
  component from the carrier's `/records/sbom.cdx.json`. `divbast-verify-images`
  checks the digest's attestation, and Renovate's dockerfile manager moves
  it. A change to how unrar is built is a change there
- **The SBOM is written from the 7-Zip ARGs and the carrier's records**,
  so it cannot go stale. The carrier's unrar component keeps its version,
  licence, source and CPE; the sbom stage adds only the binary's path, and
  fails if the component has neither a CPE nor a purl. The label is
  `io.github.divbast.scan.sboms`, which ci's scan reads; neither scanner
  sees a binary copied in otherwise
- **Every ARG pair stays adjacent and in order** (`SABNZBD_VERSION` then
  `SABNZBD_COMMIT`, `SEVENZIP_VERSION` then `SEVENZIP_COMMIT`):
  Renovate's managers read them that way
- **hadolint forgets a stage's `SHELL` when an `ARG` or `COPY` comes
  between it and the `RUN`**: each stage puts `SHELL` right before its
  first `RUN`

## Python dependencies

- **The image's Python set is a uv project**: `pyproject.toml` and
  `uv.lock` at the root. **divbast/ci's `divbast-pins`**, run with
  `go run ./cmd/divbast-ci-checkout` and then
  `go -C .ci run ./cmd/divbast-pins -C ..`, writes `pyproject.toml`
  from `python/sources.toml` and the Containerfile's DHI Python, and
  has uv lock it, keeping each locked version that still fits:
  SABnzbd's `requirements.txt` at `SABNZBD_COMMIT`, normalised, less
  `leave_out`'s packages, then `extra`'s, as the dependencies; as the
  dependency group build, what each source release `uv.lock` takes (a
  package with no pure wheel) asks for in its `[build-system]`
  requires, read from the release, checked by its sha256 and never run,
  markers judged for the image's Linux CPython, each backend's asks and
  `build`'s met together in one range, a backend the image builds from
  source itself (cffi) left out and its locked release held to them, and
  asks no release meets together an error naming both; it locks again until
  that group stays; `requires-python` the DHI Python's minor; `[tool.uv]`
  with no `exclude-newer`, so uv takes the newest release; `environments`
  CPython on Linux alone, so the Windows and macOS lines never resolve; and
  `override-dependencies`, each of `drop`'s packages under the marker
  `sys_platform == 'never'`, so uv never resolves it. It also sets
  `ty.toml`'s `python-version`. It writes every file or none: a fetch or
  uv that fails leaves each as it was. `just lint` runs it with `-check`,
  which prints a diff of each stale file, the build group read from the
  committed lock's source releases, and runs `uv lock --check
  --offline`. It needs the network, and uv and Python from `mise.toml`,
  whose `core:python` is the DHI Python's release
- **uv resolves what SABnzbd's list leaves out**: cryptography, which it
  leaves unpinned, takes the newest release in its range, and tzdata,
  which python-dateutil requires, comes in as python-dateutil's
  requirement. SABnzbd's `==` pins stand as they are
- **`python/sources.toml`** is read strictly by divbast/ci's
  `divbast-pins`: an unknown key, a missing list, or an `extra`,
  `leave_out` or `drop` with no reason fails. `leave_out` names notify2:
  desktop notifications over D-Bus, which need a desktop session and
  `DISPLAY`, which a container has neither of; SABnzbd imports it only
  inside a `try`, and notify2 cannot import without dbus-python, which
  SABnzbd's list leaves out. A `leave_out` upstream's list no longer names
  fails, so a stale one is caught. A drop the project's own dependencies
  name fails, and so does one no package requires any more: after locking,
  the tool has uv resolve the set without the overrides, and each drop
  must be in that resolve. `build` holds only what no source release's
  `[build-system]` names, each with a comment saying why: cmake, which
  scikit-build-core runs as a program; and pycparser, for cffi, built
  first into the build venv without its dependencies. Every bound a source
  release states, setuptools at 82.0.1 or older for httptools 0.9.0 and
  maturin below 2 for cryptography among them, is written by the tool and
  moves with the release the lock takes. SABnzbd's own lines stay as it
  wrote them, unversioned ones included, such as `puremagic`: lock file
  maintenance moves those
- **A set uv cannot resolve fails with uv's own message**, and nothing is
  written. A yanked release is uv's to refuse, unless a requirement pins
  it with `==`
- **A new minor of DHI's Python moves the project**, in the DHI Python
  PR, which runs divbast-pins as a post-upgrade task, and in which
  mise's `core:python` moves too: `requires-python`, `uv.lock` and
  `ty.toml`'s `python-version` all follow the Containerfile's Python

## Dependency updates

Renovate, through divbast/ci's `renovate.yml`, opens a PR for each new
input and, once every check passes, adds it to main's merge queue, which
tests it on top of main and merges it, while `SABNZBD_AUTOMERGE` is
`enabled`:

- SABnzbd's GitHub releases, pre-releases included, every tag on develop,
  read by a versioning that sorts `5.2.0RC2` below `5.2.0`;
- the unrar carrier's digest, by Renovate's dockerfile manager, from the
  `COPY --from=ghcr.io/divbast/unrar:latest@sha256:…` lines, which hold
  one digest;
- 7-Zip's GitHub releases, with the commit;
- the Python packages in `uv.lock`, by Renovate's pep621 manager, within
  `pyproject.toml`'s ranges alone (`rangeStrategy` `in-range-only`), and
  the whole lock by lock-file maintenance, on the org preset's schedule;
  each runs divbast-pins as a post-upgrade task, so the build group
  follows the source releases the lock moves to;
- the DHI images, the Python runtime and `-dev` grouped by the app
  preset, and the toolchain stage's DHI packages, from divbast/renovate-config's
  manager over `apt.toml`, grouped there;
- DHI's index date in `apt.toml`, at most daily. Every change to
  `apt.toml`, the images' included, runs `go run ./cmd/divbast-ci-checkout`
  and `go -C .ci run ./cmd/divbast-apt-lock -C ..`, so `apt.lock.json`
  moves in the same PR. `cmd/divbast-ci-checkout/main.go` is a
  byte-for-byte copy of ci's, which `go-lint` checks;
- divbast/ci's pins in the workflows. That PR runs divbast-pins too, so
  the generated files follow a new divbast-pins in the same PR, and
  `go -C test mod tidy`, so the test module follows ci's harness.

Renovate proposes no range past what `pyproject.toml` gives, which
`divbast-pins` would put back. A PR that moves SABnzbd, the DHI Python
or `uv.lock` runs `go run ./cmd/divbast-ci-checkout` and then
`go -C .ci run ./cmd/divbast-pins -C ..` as post-upgrade tasks, with uv
installed, which ci's `RENOVATE_ALLOWED_COMMANDS` allows, so
`pyproject.toml` and `uv.lock` move with it, a new Python minor's
included. A new SABnzbd whose requirements no versions meet fails that
task, with uv's own message.

## Where the shared parts live

- **divbast/ci**, checked out by `just setup` into `.ci/` at the one commit
  every workflow pins: the reusable workflows, the recipes the justfile
  imports, the Go tools in `.ci/bin/` (`divbast-verify-images`,
  `divbast-scan`, `divbast-testcount` and the rest), the acceptance
  `harness` and the `contract` suite, `divbast-pins`, and
  `go/golangci.yml`
- **divbast/renovate-config**, the presets `renovate.json` extends, beside
  this repository's own managers
- **divbast/infra**, the repository's settings, rulesets, `renovate`
  environment, `SABNZBD_AUTOMERGE`, and the DHI login

## Key commands

- `just setup`: divbast/ci into `.ci/`, then the toolchain from `mise.toml`
- `just build`: the image, `localhost/sabnzbd:dev`. It does not verify the
  images it builds from; `just ci-tools && .ci/bin/divbast-verify-images`
  does, with `DHI_USERNAME` and `DHI_TOKEN` set
- `just acceptance`, `just test`: the suite, under `ENGINE`, through
  `divbast-testcount`
- `just lint`: every lint gate: `app-lint` runs
  `.ci/bin/divbast-pins -C . -check`, and `python-lint` runs ruff and ty
  over `python/pip_check.py` and the import test's script. Needs Docker,
  logged in to dhi.io, for `docker build --check`, and the network
- `just archive`, `just scan`: the image as an OCI archive, then
  `divbast-scan` over it and the published `:latest`
- `go -C .ci run ./cmd/divbast-pins -C ..`: `pyproject.toml` and
  `uv.lock` from `python/sources.toml`
- `go -C .ci run ./cmd/divbast-apt-lock -C ..`, with `DHI_USERNAME` and
  `DHI_TOKEN` set and Docker running: `apt.lock.json` from `apt.toml`
- `just ci`: every gate, locally. Run this before committing

## Code quality

- All linter gates are enforced as errors. Any suppression needs a
  justification beside it
- **Two Go modules.** The root module is the image's own code,
  `cmd/divbast-ci-checkout` and `python/pipcheck_test.go`, and **never
  imports divbast/ci**, so Renovate, whose clone has no `.ci`, can update
  it. `test/go.mod` is the acceptance suite's: it replaces divbast/ci with
  `../.ci`. Code that imports divbast/ci goes under `test/`.
  `renovate.json` lists `test/go.mod` in `ignorePaths` (the presets' list
  restated), and after each move of ci's pin runs
  `go run ./cmd/divbast-ci-checkout`, then `go -C test mod tidy`. ci's
  `go-lint`, `go-test` and `acceptance` cover both modules
- **The acceptance suite is Go, on divbast/ci's harness**: every container
  runs under `harness.Contract("128m")`. It sets up volumes and reads files
  with the image's own Python, as root only for setup, and needs no app
  probe of its own. Unpacking is tested with the image's unrar and 7zz, on
  a RAR the test writes and a 7z 7zz makes: SABnzbd unpacks a job only
  after downloading it, which needs a news server
- **Go is modern and idiomatic, on the standard library alone**, under
  ci's `go/golangci.yml`; the image's own command imports nothing but
  the standard library. The build's Python, `python/pip_check.py`, is
  under ruff and ty, and `python/pipcheck_test.go` tests it
- A test that has never failed proves nothing: when adding one, break what
  it guards and watch it fail
- REUSE-compliant SPDX headers on every file. This repository is
  **GPL-3.0-only**; the image's licences label lists what it ships:
  SABnzbd's, every Python package's, unrar's and 7-Zip's
