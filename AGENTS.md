# AGENTS.md - 7dtd-server-apm

Host-only observability and performance analysis for Linux **7 Days to Die**
dedicated servers (target **V3.4.0**). Optional managed bridge times game methods.
Does **not** optimize the game or generate load.

Workspace root guide: [`hordeforge/.github` MODDING_BEST_PRACTICES.md](https://github.com/hordeforge/.github/blob/main/MODDING_BEST_PRACTICES.md)

## Scope

| Owns | Does not own |
|---|---|
| Process/CPU/sched/sync/runtime/memory/fs/block/net capture | Harmony performance “fixes” (use `7dtd-server-optimizer`) |
| Session store, audit, compare, budget, export, prune | Fake clients / protocol load (use `7dtd-loadgen`) |
| Optional `7dtd-server-apm-bridge.dll` instrumentation | Auto-editing EfficientServer or loadgen |
| Validity, coverage, confidence reporting | Host CCD/NUMA application (measure here; apply via systemd/`taskset`) |

## Critical rules

1. **Measure only.** Never ship optim side effects, AI LOD, or mesh budgets from this repo.
2. **Missing evidence is unavailable, never a healthy zero.** Health grades are withheld below 80% weighted coverage (`COVERAGE_MIN` in `tools/apm_suite/analysis/health.py`).
3. **Baseline vs candidate must match** workload shape, collectors, duration, and server config. Prefer scenario manifests from loadgen. `compare` enforces this itself: it rejects differing layer sets or collector selections, a capture under 5s, and durations more than 10% apart.
4. **Passwords via env only** (`SEVENDTD_TELNET_PASSWORD`, etc.). Never put secrets in child-process argv or commit them.
5. **Python: `uv` only.** Never `pip`, `python -m pip`, or system-wide installs. Python **3.11+**, Linux required.
6. **Bridge is net48** against dedicated Managed; install under `Mods/7dtd-server-apm-bridge/`. EAC must be off when using server mods.
7. **Do not open a second web listener** for bridge UI; use stock WebDashboard hooks when present.
8. **No AI attribution** in commits/docs/comments. **No em dashes** in shipped text.
9. Prefer native APIs over shelling out when adding collectors; shell collectors stay under `tools/apm/` with clear ownership.

## Build / test / bridge

```bash
uv sync --locked            # plain `uv sync` re-resolves and rewrites uv.lock
uv run 7dtd-server-apm doctor
make check                  # lint, shellcheck, HTML, WebMod, format, ty, pytest, probes
make check-ci               # the same minus check-bt; exactly what CI runs
uv tool install pre-commit # not a project dep; hooks use language: system and call make
pre-commit install         # commit-time ruff, format, ty, shellcheck; pre-push adds webui/html/pytest
make bridge-build
make bridge-install DS="/path/to/7 Days to Die Dedicated Server"
make bridge-uninstall
make clean
```

The hooks in `.pre-commit-config.yaml` shell out to the same `make` targets CI
runs, so there is no second rule set to keep in sync. Add a check to the
Makefile, not to the hook file.

## Main CLI

```bash
uv run 7dtd-server-apm capture --seconds 45 --only all
uv run 7dtd-server-apm scenario run --seconds 60 --clients 6 --actions 500 --preset standard
uv run 7dtd-server-apm monitor --interval 5
uv run 7dtd-server-apm audit SESSION
uv run 7dtd-server-apm compare BASELINE CANDIDATE
uv run 7dtd-server-apm budget CANDIDATE --baseline BASELINE
uv run 7dtd-server-apm export SESSION -o support-bundle.zip
uv run 7dtd-server-apm verify-store            # read-only restore drill over a store
uv run 7dtd-server-apm prune --keep 20 --dry-run
```

Sessions default to `~/.local/share/7dtd-server-apm/session_*` (`SEVENDTD_APM_DIR` overrides).

### Presets (`scenario run --preset`; `capture` takes `--only` only)

| Preset | Use |
|---|---|
| `standard` | Default compare runs (bridge + threads + memory + CPU sample) |
| `deep` | Broader collectors + sampled deep managed hooks |
| `forensic` | Short, high-overhead raw evidence (adds `mono_alloc`: gross-allocation churn + STW attribution - use for GC-lag diagnosis) |

## Diagnosing "laggy without CPU"

The recurring root cause is Boehm GC, not compute. Capture with
`capture --only all,alloc` (or `scenario run --preset forensic`), then read
`summary.json`: `metadata.lag_diagnosis` ranks the causes,
`metadata.gc.grossAllocMBPerSecond` is the churn (net `allocMBPerSecond` reads
~0 and misleads), the `runtime_gc` layer's `stw_pause_worst_ms` is the freeze,
`top_churn_sites`/`top_alloc_sites` name the allocators, and
`metadata.net.udp_send_mb_per_second` is chunk bandwidth (the bridge `transfers`
figure is a since-reset average). Evidence per cause: `docs/APM.md` "Lag
diagnosis". Measured findings: README "Measured bottleneck findings".

## Layout

```text
tools/apm_suite/       CLI package (Typer entry: 7dtd-server-apm) and its tests
tools/apm/             Collectors, shell helpers, bpftrace sources
tools/host_profiler/   perf/bpftrace helpers and flame conversion
bridge/ApmBridge/      Optional managed timing DLL
docs/                  APM model, bridge correlation, compatibility
scripts/               bridge build/install, checks
tests/                 repo-level gates (bridge sources, packaging, CI pins)
plans/                 Load-profile manifests and the scale-ladder harness
```

## Docs map

| Path | Role |
|---|---|
| `docs/APM.md` | Capture lifecycle, validity, operations |
| `docs/FEATURES.md` | Shipped feature inventory |
| `docs/LOAD_PROFILE.md` | Load-profile methodology and tier ladder |
| `docs/ROADMAP.md` | Planned work |
| `docs/THREAT_MODEL.md` | Attack surface, trust boundaries, risk ranking |
| `docs/APM_CS_BRIDGE.md` | Native ↔ managed correlation |
| `docs/COMPATIBILITY.md` | Game / kernel / perf / bpftrace / Mono matrix |
| `bridge/README.md` | DLL design, schema, overhead controls |
| `tools/README.md` | Backend ownership |
| `CONTRIBUTING.md` | Setup, gate, version-pair and release contract (authoritative; `AGENTS.md` does not restate it) |
| `README.md` | Front page: what it measures, quick start, measured findings |
| `TODO.md` | Phased plan and verification log |
| `CHANGELOG.md` | Per-artifact release notes; tags mirror the bridge version |
| `../7dtd-server-optimizer/docs/HOST_TUNING.md` | Host topology measured here, applied outside |

## Sibling projects

| Project | Role |
|---|---|
| `../7dtd-loadgen` | Controlled clients; APM may invoke public runner only |
| `../7dtd-server-optimizer` | Reviewed optim patches; never auto-mutated by APM |
| `../7dtd-realearth` | Terrain product; optional world under test |

Do not silently install or rewrite sibling trees.

## Stock-game research -> 7dtd-engine-research

Stock-server RE (narratives, Cecil dumps, wire and loop analysis) lives in
[`../7dtd-engine-research/`](../7dtd-engine-research/), per the workspace rule
of the same name. This repo owns host measurement, profiling, and budgeting.
Method: [`re-methodology.md`](../7dtd-engine-research/docs/meta/re-methodology.md).

## Python type checking

Use `ty` for local Python type checking. Run `uvx ty check` on the relevant paths from the project root, or `uv run ty check` if the project already pins `ty`.
