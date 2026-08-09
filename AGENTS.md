# Repository Agent Guide

This file is the entrypoint for coding agents working in MicroLink. Keep it concise and route detailed
questions to repository-owned sources.

## Start Here

1. Run `git status --short --branch` and identify the current branch and local changes.
2. Read `CONTRIBUTING.md` before changing source, build files, credentials, or workflows.
3. Select validation by changed scope; do not treat a successful compile as hardware acceptance.

## Repository Map

- `components/microlink/`: public API, protocol state, control plane, DERP, DISCO, STUN, NVS, and
  transport integration.
- `components/microlink/components/wireguard_lwip/`: vendored WireGuard/lwIP implementation. Preserve
  its license and change it only when the behavior cannot be fixed at the MicroLink boundary.
- `components/wireguard_lwip`: tracked compatibility symlink to the vendored component above. Never
  edit through both paths or replace it with a copied directory.
- `examples/`: standalone ESP-IDF applications used for compile and hardware validation. They are
  examples, not automated tests.
- `docs/ARCHITECTURE.md`: task model, data paths, and module ownership.
- `docs/LARGE_TAILNET.md`: peer, NVS, buffer, and scaling constraints.
- `docs/TAILSCALE_REFERENCE.md`: explanatory protocol references; executable code remains the source
  of current behavior.
- `TESTING_GUIDE.md`: hardware scenarios and expected observations.

## Knowledge Sources

- Current behavior: source under `components/microlink/` and observed test output.
- Public contract: `components/microlink/include/microlink.h`.
- Build and configuration: `CMakeLists.txt`, component `CMakeLists.txt`, `Kconfig`, and example
  `sdkconfig.defaults` files.
- Intended behavior: issue or PR acceptance criteria and explicit design notes.
- Explanations: README, docs, comments, and upstream history. Report conflicts with code instead of
  silently choosing the prose.

## Safety Boundaries

- Never commit auth keys, Wi-Fi credentials, private keys, SIM data, generated `sdkconfig`, build
  output, device logs, or real peer identities.
- Do not flash, erase flash, reset NVS, rotate identity, or connect to a credentialed control plane
  without explicit authorization.
- Treat changes to crypto, WireGuard packet handling, endpoint trust, DERP fallback, NVS layout,
  public API, task lifetime, and memory sizing as high risk. Require focused review and hardware
  evidence in addition to a build.
- Keep the library usable as an ESP-IDF component. Do not add StackChan product logic to this repo;
  expose generic capabilities and keep product lifecycle code in the consumer.
- Do not follow floating upstream branches in consumer builds. Consumers must pin a reviewed commit.

## Workflow

- Work on a focused branch; do not commit feature work directly to `main`.
- Keep upstream synchronization in its own PR so imported changes and local changes remain reviewable.
- Match existing C style in the surrounding file. No repository-wide formatter is currently defined.
- Add or update validation whenever a failure is security-relevant, user-visible, or likely to recur.
- Summarize build status separately from hardware, Tailnet, direct-path, and DERP-path results.

## Validation

```bash
./scripts/repo-harness doctor
./scripts/repo-harness quick
./scripts/repo-harness build-basic
./scripts/repo-harness all
```

`quick` is the required PR check. Source, CMake, Kconfig, or public-header changes also require
`build-basic`. Network, crypto, NVS, recovery, and routing changes require the relevant manual matrix
from `TESTING_GUIDE.md` on real hardware.
