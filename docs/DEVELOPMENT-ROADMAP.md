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
