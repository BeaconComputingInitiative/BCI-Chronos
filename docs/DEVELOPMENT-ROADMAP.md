<!-- BEACON COMPUTING INITIATIVE | Developer: Chance Joaquin Boone | Developer Seal: CJB-DEV-2026-12 -->
# Development roadmap

**Beacon Computing Initiative** · Developer Seal: `CJB-DEV-2026-12`  
Public documentation · 2026-12-12

## Open work, in dependency order

- Reconcile the current application service and confirm the actual running build and rollback point.
- Reproduce the selected native decoder evaluation and export lineage; preserve the decoder-only control.
- Investigate behavioral failure, EOS handling and context sensitivity; qualify candidate changes against development data without touching the independent holdout.
- Run the independent holdout once selection is complete; establish explicit behavioral acceptance thresholds before promotion.
- Qualify an isolated native GUI preview with action interfaces disabled or permission-gated; test voice, cancellation and recovery.
- Demonstrate live rendering at the established 58 FPS threshold and verify deployment rollback before any production cutover.
- Reconcile the release evidence with BCI governance; retire Qwen only after the replacement is separately authorized and qualified.

These are proposed engineering steps, not committed delivery dates or claims of completed implementation.

## Qwen retirement acceptance gate

Mark the migration PASS if and only if the actual Chronos service and executable are identified, the native checkpoint and backend are pinned, the deployed request path is traced to native inference, Chronos starts and completes qualified GUI requests with Qwen unavailable, no active Chronos configuration or dependency invokes Qwen, failure tests confirm no fallback, and integration, performance, authorization and rollback gates pass. Preserve historical documentation; do not confuse source-text references with executable dependencies. Any missing evidence leaves the migration HOLD. A rollback to a historical Qwen-backed build is not a successful native-only deployment.

## Applied engineering direction

After native language qualification, develop repository-aware coding assistance, reviewed patch proposals, scoped FORGE workspace access, sandboxed command execution, and personalized desktop workflows. Separate capability evaluation from authorization, and verify failure, cancellation, recovery and rollback. CITADEL integration proceeds if and only if those interface and isolation gates pass.
