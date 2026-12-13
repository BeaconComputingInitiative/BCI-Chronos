# Benchmarks and limitations

**Beacon Computing Initiative** · Developer Seal: `CJB-DEV-2026-12`  
Public documentation · 2026-12-12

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
