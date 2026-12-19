<!-- BEACON COMPUTING INITIATIVE | Developer: Chance Joaquin Boone | Developer Seal: CJB-DEV-2026-12 -->
# BCI Chronos

**Beacon Computing Initiative** · Developer Seal: `CJB-DEV-2026-12`  
**Lead developer:** Chance Joaquin Boone  
**Documentation baseline:** 2026-12-13 · Public documentation only

Chronos is a local-first personal intelligence and software engineering assistant in research and development. It began on December 1, 2026 as a scheduler with a local Qwen assistant and evolved into a voice-driven executive assistant with approved memory, calendar review, and a responsive conversation interface.

**Official website:** [Beacon Computing Initiative](https://beaconcomputinginitiative.com/) · [Current DEMETER & IRIS research](https://beaconcomputinginitiative.com/demeter/) · [CITADEL](https://beaconcomputinginitiative.com/citadel.html)

**Portfolio note (2026-12-19):** This repository preserves the earlier CHRONOS assistant and presentation-layer development record. IRIS is the successor presentation identity in the current public DEMETER research program. The dated CHRONOS architecture and qualification results below remain historical records, not claims of current production operation.

## Product direction — December 2026

CHRONOS is a local-first personal intelligence and software engineering assistant derived from BCI's proprietary ORBIT11 architecture. Its intended capabilities include contextual coding assistance, voice interaction, governed persistent memory and desktop productivity. It is targeted primarily at small-to-mid-sized software development companies through CITADEL + CHRONOS. FORGE integration is a development objective, not an implemented or qualified feature. Calendar and scheduling research remains part of the application lineage.

The planned coding assistant must distinguish explanation, proposed edits and authorized execution. Workspace access is scoped; changes and command execution require applicable user authorization and qualification. No silent third-party language-model fallback is permitted. The native migration remains HOLD.

Related projects: [ORBIT11](https://github.com/BeaconComputingInitiative/BCI-Orbit11) (foundational intelligence) and [CITADEL](https://github.com/BeaconComputingInitiative/BCI-CITADEL) (enterprise workspace).

## Proprietary intelligence engine — target architecture

Chronos is being developed around BCI's proprietary ORBIT11-derived native language engine. Qwen is a retired **design dependency** in the target architecture, not a permitted production backend or fallback. Actual runtime retirement is still unverified: the last available deployment evidence does not establish a completed native cutover. A native-only release must fail closed if its qualified engine is unavailable rather than silently invoking Qwen or another substitute language model.

Whisper and Kokoro are separate speech-interface dependencies in the documented preview; this does not imply that those components are proprietary BCI models.

## From ORBIT11 to Chronos

The original application and the native intelligence experiment are separate development tracks. The original used Qwen3-4B through llama.cpp, local Whisper recognition, Kokoro speech synthesis, FastAPI and SQLite. The native track derives a text-generation candidate from the private ORBIT11 foundation, rather than treating the existing Qwen assistant as ORBIT11.

The frozen ORBIT11 foundation was qualified for classification and engineering checks, not conversation. A native decoder was recovered and trained, with a separately controlled residual adapter. Native-03 continued from the Native-02 decoder alone. Its validation loss fell from 2.242398 to 2.144629 (4.36%), but its exported adapter gave no additional gain and the decoder-only behavioral probe passed 0 of 13 cases. The selected decoder is a research baseline, not a production assistant.

ORBIT11's current architectural direction is Unified Modular Intelligence: composable qualified abilities, dynamic composition and state loops, with separately governed execution interfaces. The older fixed seven-network topology is superseded. Chronos applies this direction by separating language generation, voice interaction, memory and calendar authorization. This is a design direction, not a claim that every ability is implemented in Chronos.

## December 13 research update

The Generation 11 CITADEL candidate reportedly passed 33 native integration and regression tests; full acceptance and production migration remain HOLD. CHR-TRAIN-DEV-02 trained the expanded native ORBIT11-derived decoder on 10,929 developer-assistant examples for two epochs. Held-out loss fell by 45.89% and teacher-forced token accuracy rose from 22.14% to 53.90%, but independent exact generation remained 0/12 and EOS termination regressed. A 482,423-sequence reasoning corpus was structurally prepared; an independent entailment audit reportedly agreed with all 3,000 pilot labels. Native logical reasoning training and before/after intelligence evaluation remain pending. The corpus is not released here, and commercial training rights remain under review.

## Status

| Track | Last documented result |
| --- | --- |
| Application | CH-12–14 restored after a performance rollback; current live state unverified |
| Native decoder | DEV-02 experimental candidate; free-generation qualification HOLD |
| Native adapter | No demonstrated gain in the selected export |
| Native GUI | CITADEL native integration candidate reported; complete acceptance and live binding unverified |
| Production migration | HOLD; Qwen retirement not established |

## Documentation

- [Project origin](docs/PROJECT-ORIGIN.md)
- [Developer log — 89 entries](docs/DEVELOPER-LOG.md)
- [ORBIT11 derivation](docs/ORBIT11-DERIVATION.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Unified Modular Intelligence](docs/UNIFIED-MODULAR-INTELLIGENCE.md)
- [Voice interface](docs/VOICE-INTERFACE.md)
- [Training methodology](docs/TRAINING-METHODOLOGY.md)
- [Benchmarks and limitations](docs/BENCHMARKS.md)
- [Governance](docs/GOVERNANCE.md)
- [Development roadmap](docs/DEVELOPMENT-ROADMAP.md)
- [Changelog](CHANGELOG.md) · [Developer seal](DEVELOPER-SEAL.md) · [Integrity manifest](SHA256SUMS)

## Publication boundary

This is a documentation repository, not an installable release. No source code, model weights, private training data, personal file links, credentials or private messages are distributed. Historical measurements are reported observations, not newly reproduced benchmarks. No open-source license is asserted for the private implementation. The developer seal is an attribution label, not a digital signature.

Once the documentation set is checked out, verify its exact bytes with `sha256sum -c SHA256SUMS`. The manifest excludes itself to avoid a circular digest.
