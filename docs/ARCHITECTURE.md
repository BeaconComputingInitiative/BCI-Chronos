# Chronos architecture

**Beacon Computing Initiative** · Developer Seal: `CJB-DEV-2026-12`  
Public documentation · 2026-12-12

## Historical operational application

```text
Microphone / text -> conversation interface -> local Qwen runtime
               speech recognition (Whisper)     |
                                                  v
                            response stream -> Kokoro -> audio
                                                  |
                           policy/approval boundary -> calendar and memory
                                                  |
                                               SQLite
```

FastAPI coordinates the application; local model services perform inference. The spherical visualizer represents listening, thinking and speech state. Speech playback is cancellable. Calendar imports are previewed and memory writes require permission. The last documented live rollback restored CH-12–14; present host health is unknown.

## Proposed native preview

```text
Text / speech input -> interface -> ORBIT11-derived native decoder
                                        |
                                 response preview
                                        |
                          speech output (separate adapter)

Calendar / persistent memory / external actions: isolated or disabled
```

The preview is a research design, not an installed system. Native-only intelligence is the target; retaining speech components in a preview does not establish native speech-model replacement. The preview must not inherit operational permissions from the earlier application. A future deployment requires explicit integration, performance and rollback qualification.
