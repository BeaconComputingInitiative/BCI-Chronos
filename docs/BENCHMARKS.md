# Benchmarks and limitations

**Beacon Computing Initiative** · Developer Seal: `CJB-DEV-2026-12`  
Public documentation · 2026-12-13

Historical measurements, not reruns for this publication. Hardware, workloads and splits differ; comparisons are valid only within their documented experiments.

| Observation | Result | Interpretation |
| --- | --- | --- |
| Warm Qwen first token | ~0.17 s | Not end-to-end audible latency |
| JFK recognition sample | 0 word errors | One sample, not general WER |
| CH-11 active rendering | 59.7 FPS | Historical local run |
| CH-12–14 live tests | 21/21 | Historical application qualification |
| CH-15–18 live rendering | 54.6 / 50.7 FPS | Below 58 FPS gate; rollback |
| Native-02 decoder loss | 2.242398 | Development baseline |
| Native-03 decoder loss | 2.144629 | 4.36% lower; perplexity ~8.54 |
| Native-03 exported adapter loss | 2.144629 | No added benefit |
| Native decoder-only probes | 0/13 | 5 wrong; 8 token-limit without EOS |
| Independent holdout | Not run | Generalization unqualified |

Synthetic memorization, termination and structural checks are not evidence of reliable conversational ability. Native production integration remains HOLD. See the [developer log](DEVELOPER-LOG.md) for dates and experiment context.

## December 13 — DEV-02 and reasoning preparation

Reported results from the local DEV-02 training result and reasoning qualification reports; not independently rerun for publication.

| Metric | Parent | DEV-02 review candidate |
| --- | ---: | ---: |
| Validation loss | 2.823974845 | 1.532513733 |
| Test loss | 2.824728438 | 1.528487242 |
| Teacher-forced test token accuracy | 22.14% | 53.90% |
| Teacher-forced exact sequence | 0/2,787 | 0/2,787 |
| Free-generation exact | 0/12 | 0/12 |
| Natural EOS | 5/12 | 1/12 |

Training: 10,929 examples, 1,904 validation, 2,787 test; two epochs, best epoch two; 1,032.247 seconds. Frozen tensors unchanged as reported; 42 tensors changed. Test loss fell 45.89%. Shared synthetic templates across partitions limit independent generalization. Free generation showed repetition and incorrect entities. Historical retention and ability classification were not run.

| Additional observation | Result | Scope |
| --- | --- | --- |
| CITADEL integration regression | 33/33 reported | Bounded candidate checks, not production readiness |
| ProofWriter compiled sequences | 473,983 | Structural qualification |
| CLadder compiled sequences | 8,440 | Evaluation only |
| Local source projection | PASS | Independent source projection verification |
| Pilot entailment agreement | 3,000/3,000 reported | Label verification, not model accuracy or full proof-graph audit |
| Native 60-question intelligence benchmark | Not run in reviewed evidence | Before/after comparison pending |
| Three-arm reasoning experiment | Not run in reviewed evidence | Training authorization and rights review pending |

Production, semantic generalization and historical retention remain unqualified.
