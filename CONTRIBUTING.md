# Contributing

MicroLink is an embedded network component. Changes can compile successfully and still fail only under
NAT, DERP, reconnect, memory pressure, or long-running hardware conditions. Keep changes focused and
record the evidence needed to review them.

## Local Setup

Clone the maintained fork and confirm its remotes:

```bash
git clone https://github.com/polaris-cloud/microlink.git
cd microlink
git remote -v
```

The normal remote layout is:

- `origin`: `polaris-cloud/microlink`, where feature branches and PRs are published.
- `upstream`: `Csontikka/microlink`, reviewed and synchronized through dedicated PRs.

Activate an ESP-IDF environment before build validation:

```bash
source <path-to-esp-idf>/export.sh
./scripts/repo-harness doctor
```

The harness reports a blocked build environment rather than installing or selecting an SDK for you.

## Change Workflow

Start from the maintained fork's current `main`:

```bash
git fetch origin upstream
git switch main
git pull --ff-only origin main
git switch -c agent/<short-description>
```

Keep upstream synchronization separate from feature or fix work. Review upstream commits, resolve
behavioral differences explicitly, then update consumer pins only after validation.

Before committing:

```bash
./scripts/repo-harness quick
./scripts/repo-harness build-basic
git diff --check
git diff --stat
```

Push the branch and open a draft PR. The PR should explain the changed behavior, affected protocol or
resource boundary, validation performed, and any hardware or network scenario that remains untested.

## Validation Matrix

| Change scope | Required validation |
| --- | --- |
| Guidance, scripts, or CI only | `./scripts/repo-harness quick` |
| C source, headers, CMake, Kconfig, or examples | `quick` and `build-basic` |
| Public API or NVS layout | Above, compatibility review, and migration/reset impact |
| WireGuard, crypto, endpoint trust, DERP, STUN, DISCO, routing, or recovery | Above plus focused real-device tests |
| Memory sizing or task lifecycle | Above plus heap, stack high-water, restart, and soak evidence |

Hardware validation must record the board, ESP-IDF version, firmware commit, underlay network, peer,
direct/DERP route, duration, and observed result. Flashing and NVS erasure are manual operations and
must not be hidden inside repository validation scripts.

## Credentials And Device Data

Use ignored `sdkconfig`, `sdkconfig.credentials`, or local menuconfig values for credentials. Never
paste reusable auth keys, private keys, Wi-Fi passwords, SIM identifiers, real peer names, control-plane
responses, or device logs containing those values into commits, issues, or PRs.

Example credential files must contain unmistakable placeholders. If a secret is committed, revoke it
before rewriting history and report the exposure through the repository's security channel.

## Pull Requests

- Keep one behavior change per PR when practical.
- Link the motivating issue or consumer requirement.
- Call out public API, NVS, task, memory, routing, and security effects.
- Include commands that actually ran and distinguish PASS, FAIL, BLOCKED, and SKIPPED.
- Leave the PR in draft while required hardware or network validation is outstanding.
