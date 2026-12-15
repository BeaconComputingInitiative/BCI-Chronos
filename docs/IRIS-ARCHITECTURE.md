<!-- BEACON COMPUTING INITIATIVE | Developer: Chance Joaquin Boone | Developer Seal: CJB-DEV-2026-12 | 2026-12-15 | Document allocation pending registry reconciliation -->
# IRIS — Current graphics architecture

**Status:** Approved direction; implementation and qualification pending.

```text
DEMETER (intelligence, inference, memory)
    | versioned authenticated event / request adapter
    v
IRIS (rendering, shaders, animation, interaction)
    |                         |
Native desktop             CITADEL client
```

## Boundaries

The rendering framework owns graphics, state mapping, UI and audio presentation. DEMETER owns inference, knowledge, adaptive learning and persistence. CITADEL owns the governed application environment and scoped execution. No graphical event grants permission to execute commands, change memory or train a model.

IRIS may display a DEMETER operational state if and only if the event is authentic, current, supported by the interface contract and associated with the connected runtime. An unavailable runtime must be shown as disconnected or HOLD. A rendering process may run without any model. Any independent speech component must be documented accurately and must not silently replace DEMETER inference.

A shared runtime is preferred for authorized desktop and CITADEL clients on one machine; customer deployments remain separately isolated. Authentication, scoped requests, event validation, cancellation, failure handling and sandbox boundaries are required. Avoid duplicate model loading and concurrent memory writes.

## Engineering targets

Reusable rendering backend and shader library; deterministic state-driven animation; graphical and audio visualization; responsive, accessible controls; frame pacing and GPU/CPU/RAM measurement. OpenGL, WebGL and GLSL are candidate technologies, not a claim of an implemented cross-platform stack.

Historical CHRONOS assistant architecture remains in [ARCHITECTURE.md](ARCHITECTURE.md); it is not the current backend contract.
