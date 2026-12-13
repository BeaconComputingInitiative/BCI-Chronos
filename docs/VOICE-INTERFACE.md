# Voice interface

**Beacon Computing Initiative** · Developer Seal: `CJB-DEV-2026-12`  
Public documentation · 2026-12-12

The historical voice stack used local Whisper speech-to-text and Kokoro-82M text-to-speech, following an initial Piper/eSpeak prototype. The approved CHRONOS-SIGNATURE-v2.1 voice preview used a male blend at 1.25x speed, with warmth increased by 8% and harshness reduced by 12%. The application streamed phrases, prepared subsequent audio ahead of playback, supported interruption and paused listening during speech to reduce feedback.

The Stage 09 resident recognition service reduced repeated model initialization. CH-11 added a spherical visualizer and CH-11.2 introduced audio-reactive motion. Historical fixture tests do not establish physical microphone performance on every configuration. The proposed native preview would retain a separately isolated speech interface; native speech models are not claimed to be qualified.
