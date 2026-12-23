# WASAPI default endpoint activation experiment

Tracking upstream issue kcat/openal-soft#1346.

## Implementation constraints

- Opt-in desktop playback only; explicit endpoint selection, capture and UWP remain unchanged.
- Resolve the asynchronous activation API at runtime to preserve older Windows compatibility.
- Use a heap-owned COM completion handler with an independent event and reference-counted lifetime. Do not reuse the stack-owned UWP handler for desktop activation.
- Fall back to the existing IMMDevice activation path on unsupported systems or activation failure.
- Preserve the existing spatial and exclusive-mode paths until their behavior is verified.
- Verify format and channel layout after endpoint changes; do not assume the initial mix format remains valid.

## Regression matrix (not yet executed)

| Scenario | Expected behavior |
| --- | --- |
| Opt-in disabled | Existing behavior unchanged |
| Explicit endpoint | Remains pinned to selected endpoint |
| API unavailable | Existing activation path succeeds |
| Async activation fails | Existing activation path attempted |
| Default endpoint changes, same format | Playback continues or recovers without stale client access |
| Stereo to multichannel / 44.1 to 48 kHz | No invalid buffer or channel assumptions |
| Bluetooth disconnect/reconnect | No deadlock or use-after-free |
| Repeated open/reset/close | No leaked COM references or handles |
| Capture and UWP | Existing behavior unchanged |

Run Windows x64 Debug and Release builds and physical endpoint switching tests before proposing upstream changes. This document records acceptance criteria, not verified results.
