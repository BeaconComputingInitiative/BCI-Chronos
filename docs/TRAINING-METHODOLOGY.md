# Training methodology

**Beacon Computing Initiative** · Developer Seal: `CJB-DEV-2026-12`  
Public documentation · 2026-12-12

The experimental workflow separates dataset admission, decoder learning, adapter learning and deployment qualification. Training records must be admitted if and only if authorization, provenance, integrity, schema, partition and length checks pass. Source-thread grouping prevents correlated examples from crossing development splits; independent holdout evidence is kept separate from checkpoint selection.

1. Pin the native foundation and verify load/identity behavior.
2. Audit the authorized corpus; reject duplicates, invalid or unauthorized records.
3. Train the decoder; record actual stopping epochs and validation loss.
4. Freeze the decoder before the separate adapter phase; verify no base drift.
5. Compare exported artifacts to their pinned controls, not merely training logs.
6. Evaluate behavior, EOS termination, factual discrimination and generalization independently of loss.

Native-03 resumed from the Native-02 decoder alone. Its selected checkpoint improved development loss, but the exported adapter provided no additional benefit. A separate longer-context derivative was tested structurally; that does not prove long-context learning. No training data, source messages or weights are distributed by this repository.
