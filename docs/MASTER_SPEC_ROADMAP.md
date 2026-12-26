# PROJECT ITACHI — Execution Roadmap

This roadmap operationalizes the consolidated v2.0 specification while preserving the existing C#/.NET 10 Windows architecture. It deliberately distinguishes repository presence from verified behavior.

## Engineering rules

1. Keep the current service, Guardian, named-pipe IPC, spatial cockpit and settings architecture. Add adapters behind typed interfaces; do not replace the working product with a demo.
2. No paid usage: additional spending remains INR 0 until the owner explicitly changes it.
3. No secrets in source, commits, logs, screenshots or plain-text settings.
4. Mail, pages, files and model output are untrusted data, never permission.
5. External messages, publication, payments, deletion, new access and OS power actions require fresh scoped approval.
6. Every change must have a test and honest evidence. Do not label a feature complete from a stub, fixture or successful compile alone.
7. Use a separate feature branch for each substantial workstream and preserve the owner's existing work.

## Work sequence

| Priority | Workstream | Deliverable | Exit evidence |
|---|---|---|---|
| P0 | Baseline and reproducibility | Clean Windows build, test report, dependency/license inventory, config backup/restore | CI and target-Windows build logs; clean install test |
| P1 | Runtime configuration | One validated configuration for timezone, routine, budget, autonomy, discipline, resource and execution profiles | Validation/unit tests; settings round-trip; zero-cost default test |
| P1 | Task/event reliability | Typed task envelopes, durable state transitions, idempotency keys, bounded retries, cancellation propagation | Restart/retry/cancel tests; no duplicate external effects |
| P1 | Permission/security hardening | Capability inventory, approval binding, taint propagation, audit coverage, emergency-stop verification | Adversarial tests and redacted audit evidence |
| P2 | Provider hub | Multiple named provider profiles, model enumeration, endpoint validation, provider health and cost/quota status | Fake-server tests plus owner-run live checks |
| P2 | Native voice | Gemini Live adapter validation, local ASR/VAD/TTS fallback, barge-in and reconnect handling | Recorded English/Hindi/Hinglish samples and measured latency |
| P2 | Windows vision/control | UIA-first actions, active-window context, visible cursor, screen permission state, cancellation | Windows tests across Explorer, Chrome and editor |
| P2 | Desktop experience | Real alpha overlay, click-through, non-activating behavior, optical core and reduced motion | Screenshots/video over real windows; DPI/multi-monitor tests |
| P3 | Creator workflow | Video lifecycle, sponsorship dependencies, invoice state, planning and sourced research | Fixture and authorized account tests |
| P3 | Connectors | Gmail, Calendar, Drive, Sheets, YouTube, GitHub capability and scope reporting | Token-expiry, revoked-scope, quota and partial-failure tests |
| P3 | Cloud/mobile | Independent scheduled jobs, encrypted sync, queueing and pairing revocation | Separate-host test with desktop offline and reconnect |
| P4 | Advanced features | Skill Forge sandbox, office documents, maps, media studio, Spotify and smart-home adapters | License review, sandbox tests and owner-authorized integration tests |
| P5 | Release hardening | Installer, upgrade/uninstall, crash recovery, accessibility, soak and resource tests | Reproducible release artifacts and full acceptance matrix |

## Immediate next implementation slice

1. Validate and centralize the runtime configuration without changing existing defaults unexpectedly.
2. Add unit tests for timezone and routine parsing, invalid values, autonomy modes and zero-cost behavior.
3. Expose configuration validation errors in Settings rather than silently accepting malformed values.
4. Run the full Windows CI build and tests; fix regressions before beginning another feature.
5. Update `STATUS.md`, `DECISIONS.md` and `TEST_REPORT.md` with actual evidence.

## Release gates

A milestone can be called **Functionally Verified** only after it passes the relevant tests on the declared target platform. A successful GitHub commit, static UI, fixture response or Linux-side inspection is not a Windows acceptance test.

The final release requires the complete acceptance matrix from PROJECT ITACHI v2.0, a reproducible Windows installer, clean install/upgrade/uninstall tests, no secret leakage, and an honest list of any blocked or owner-authorized features.
