<!-- BEACON COMPUTING INITIATIVE | Developer: Chance Joaquin Boone | Developer Seal: CJB-DEV-2026-12 | 2026-12-15 | Document allocation pending registry reconciliation -->
# IRIS — Development and qualification roadmap

**Status:** Development objectives; production HOLD.

| Stage | Acceptance evidence |
| --- | --- |
| G00 — Inventory | Identify actual visual source, dependencies, versions and rollback baseline |
| G01 — Separation | Rendering operates without inference; no model or memory ownership |
| G02 — Rendering | Shader correctness, resize, frame pacing, stability and resource measurements |
| G03 — State adapter | Authenticated DEMETER events, explicit unavailable state, cancellation and negative tests |
| G04 — Desktop | Native launch, input/audio permissions, accessibility, restart and rollback |
| G05 — CITADEL | Sandboxed interface, scoped runtime access, isolation and concurrent client tests |
| G06 — Qualification | Reproducible performance and regression evidence; release approval |

Measure FPS, p50/p95/p99 frame time, startup time, interaction latency, dropped frames, CPU, GPU and RAM against a recorded hardware/software baseline. The historical 58 FPS target is not proof of current performance and must be validated or revised for the target hardware.

Promotion is permitted if and only if compatibility, rendering correctness, resource budgets, security boundaries, integrity, regression and rollback requirements pass. Public documentation alone does not qualify an executable. No website change is included.
