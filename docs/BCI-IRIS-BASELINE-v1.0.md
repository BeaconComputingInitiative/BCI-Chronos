# BEACON COMPUTING INITIATIVE
## IRIS — Frozen Graphics and Voice Reference Baseline v1.0

- Lead developer: Chance Joaquin Boone (CJB)
- Developer seal: CJB-DEV-2026-12
- Decision date: 2026-12-15 (America/Los_Angeles)
- Baseline: BCI-IRIS-BASELINE-v1.0
- Status: FROZEN SPECIFICATION — owner-approved; executable recovery and production HOLD
- Registry: formal document number and revision pending authoritative allocation; no number invented.
- Integrity: BCI-IRIS-BASELINE-v1.0.md.sha256 (detached SHA-256).

### 1. Authority and scope

The recovered CHRONOS graphics and voice specification is now the reference baseline for IRIS (Intelligent Rendering and Interface Systems). Preserve the original visual and acoustic character. DEMETER owns intelligence, inference, learning and memory; IRIS owns presentation, rendering, speech interaction and visual state mapping; CITADEL provides a governed application environment. Desktop and CITADEL integrations are targets, not newly qualified implementations. The freeze does not certify missing source code, approve production deployment, or transfer ownership of model weights. No website change is authorized.

### 2. Graphics baseline

Historical design designation: CHRONOS-GRAVITATIONAL-CORE-v1.0. Preserve that name in provenance; the current specification belongs to IRIS.

- Persistent spherical orb, visible throughout all operational states when the interface itself is visible. Maintain its overall shape while color, motion, brightness and energy change.
- GLSL/WebGL2 rendering design: illuminated pulsating plasma core, atmospheric glow, inward gravitational vortices, radial acceleration, curl-noise circulation, energy compression, surface tension and inward volumetric filaments. Particles regenerate at the outer boundary; microphone and synthesized speech drive motion, brightness and contraction. These are procedural visual simulations, not a physical gravity model or evidence of neural activity.
- Preserve BCI maroon/cyan identity; recovered design palette includes obsidian #080B10, maroon #800020, crimson #DC143C, cyan #00D9FF and deep blue #0077B6. Gold and white are accents. Exact original shader constants require source recovery.
- Response feed, text input and transparent expandable Liquid Glass panel. Preserve the historical CITADEL lens/orb design as a distinct presentation component pending source verification.

| State | Frozen reference color | Motion / behavior |
| --- | --- | --- |
| Standby | Maroon | Low-energy rotation |
| Listening | Cyan | Audio-reactive illumination |
| Transcribing | Deep blue | Processing animation |
| Thinking | Crimson/maroon | Gravitational convergence |
| Generating | Cyan/gold | Increased visual activity |
| Speaking | Cyan/white | Speech-reactive plasma and particles |
| Disconnected / HOLD | Explicit status indicator | No simulated inference or speaking activity |

The six original state mappings are frozen as the agreed design reference; exact historic color constants and transitions have not been checked against executable source. The disconnected indicator is a required integration guard, not a recovered visual effect.

### 3. Source recovery inventory

Expected historical graphics components (names from design records; existence and bytes not yet independently verified): sphere.vert.glsl, sphere.frag.glsl, core.vert.glsl, core.frag.glsl, atmosphere.frag.glsl, particles.vert.glsl, particles.frag.glsl, noise.glsl, renderer.js, audio-uniforms.js, state-controller.js, quality-controller.js. CITADEL references: LiquidOrb.qml and lens.frag; locate and verify actual revisions before reuse.

### 4. Frozen voice baseline

Original designation: CHRONOS-SIGNATURE-v2.1; IRIS alias: IRIS-SIGNATURE-v2.1. Preserve the original approved configuration dated 2026-12-01, with no acoustic redesign.

| Parameter | Frozen value |
| --- | --- |
| Synthesizer | Kokoro-82M |
| Male voice blend | Michael 55%, Onyx 30%, Fenrir 15% |
| Neural speaking speed | 1.25x |
| Pitch shift | None |
| Gaussian warmth | +8% at 180 Hz, width 100 Hz |
| Gaussian harshness reduction | -12% at 5500 Hz, width 1800 Hz |
| Soft saturation | tanh(1.10*x)/1.10 |
| Recorded peak amplitude | 0.8414 (historical preview; not a universal output target) |
| Boundary fades | 20 ms |
| Processing | Local only |

Retain Whisper Base.en speech recognition, local resident recognition service, streamed phrase synthesis, advance preparation of upcoming audio, cancellation/interruption, and listening suppression during playback to reduce feedback. Hands-free/wake-word and physical microphone behavior must be independently qualified. Kokoro and Whisper are third-party speech components, not proprietary IRIS or DEMETER models.

Historical asset inventory: CHRONOS-SIGNATURE-ACTIVE.wav, voice.py, microphone.py, microphone.js, models/kokoro-v1.0.onnx, models/voices-v1.0.bin, models/ggml-base.en.bin. Historical integrity inspection reported these files OK; current bytes and audio sample not recovered. Do not regenerate or substitute an approximation and label it original.

### 5. Historical performance and acceptance

| Historical release | Active FPS | Standby FPS | Hidden FPS |
| --- | ---: | ---: | ---: |
| CH-11 | 59.7 | 20.7 | 0 |
| CH-11.2 | 60.0 | 20.4 | 0 |
| CH-15–18 live trial 1 | 54.6 | Not reported | Not reported |
| CH-15–18 live trial 2 | 50.7 | Not reported | Not reported |

The last two trials missed the 58 FPS gate; automatic rollback restored CH-12–14. CH-11.2 is the preferred graphics recovery target, with CH-12–14 preserved as the historical live rollback baseline. Active target 60 FPS, minimum historical acceptance 58 FPS under comparable live workload; standby approximately 20 FPS and hidden 0 FPS. Record actual target hardware, test method, frame timing, dropped frames, CPU, GPU, RAM, speech latency and physical microphone performance. Do not present historical results as fresh benchmarks.

Historical audio observations: four-thread Whisper median 3.524 seconds and zero word errors on one JFK sample; Kokoro fastest reported real-time factor 0.8585 at six threads. These are scoped observations, not general recognition accuracy or full conversation latency. Preserve four-thread shared-use recommendation as a historical tuning reference, not a mandatory universal setting.

### 6. Freeze and change control

- This document defines the immutable reference specification v1.0. Preserve original historical artifacts and their hashes; recover actual shader, UI and voice bytes separately.
- A component conforms if and only if its identity, source provenance, integrity and applicable visual/audio reference checks pass. Qualify graphics independently of intelligence inference.
- IRIS may indicate a DEMETER state if and only if the connected runtime supplies an authenticated, current, valid event; otherwise display disconnected/HOLD.
- A successor baseline may be issued if and only if the developer approves a versioned change, its effects are documented, regression and rollback evidence passes, and registry allocations and new detached hashes are recorded. Do not silently overwrite v1.0.
- Production promotion remains HOLD until actual recovered implementation, target hardware, integration, security and rollback qualification pass. No private data, weights, credentials or unreleased source are authorized for public publication by this freeze.

### 7. Evidence and limitations

Pinned public historical documentation (CHRONOS commit 91ed768688b1ac7f9ec00053dc1299b263f75548):
- https://github.com/BeaconComputingInitiative/BCI-Chronos/blob/91ed768688b1ac7f9ec00053dc1299b263f75548/docs/DEVELOPER-LOG.md (CHR-028–030, CHR-035, voice and latency history)
- https://github.com/BeaconComputingInitiative/BCI-Chronos/blob/91ed768688b1ac7f9ec00053dc1299b263f75548/docs/VOICE-INTERFACE.md
- https://github.com/BeaconComputingInitiative/BCI-Chronos/blob/91ed768688b1ac7f9ec00053dc1299b263f75548/docs/BENCHMARKS.md
- https://github.com/BeaconComputingInitiative/BCI-Chronos/blob/91ed768688b1ac7f9ec00053dc1299b263f75548/docs/ARCHITECTURE.md

Original private evidence titles: BASELINE.md (approved voice); DIAGNOSTICS.txt (2026-12-01 source-integrity inspection); CHRONOS System Architecture Map.png; prior CH-11.2 design discussions. The design records establish the selected reference, but the full original source, waveform and original package digests are not independently available in this session. A developer seal is an attribution label, not a cryptographic signature.
