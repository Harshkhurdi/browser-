# Sequoia Browser engineering rules

Build a personal macOS browser on the owner's Mac. Use the existing Antigravity subscription and free local tools. Never purchase credits, enroll in a developer program, configure billing or publish an app. Keep the React prototype, assets, package files and web configuration read-only. Native sources, tests and build configuration belong in `native/`. Keep user profiles and test outputs outside version control.

## Start every phase

Read the current phase in [Prompts](ANTIGRAVITY_PROMPTS.md) and [Requirements](ANTIGRAVITY_SOP_AND_REQUIREMENTS.md), then [Setup](OPEN_SOURCE_STACK_AND_SETUP.md), [Security](SECURITY.md), [Privacy](PRIVACY.md) and [Testing](TESTING.md). Read the full relevant sections directly. Do not inline all documents into an always-on rule. Use the repository root as the workspace. Inspect Git status and protect pre-existing edits.

Security and privacy constraints govern implementation. Requirements define behavior, setup defines commands, and prompts select scope. Raise unresolved conflicts before changing the affected behavior. Never copy a simulated URL mapping into navigation.

## Model assignments and ownership

Keep **Neon (xhigh)** as main worker and orchestrator. Keep **Neon (high)** for every specialist. Check the actual model and thinking level in Antigravity. A Markdown label alone cannot select a model. Keep the owner's settings. If per-agent reasoning cannot be confirmed, report that limitation before dispatch and request direction for that step. Do not silently substitute a model or claim parallel work that did not happen.

Phase 0 is solo. In later phases the lead defines shared interfaces first, then can run independent specialists in parallel. Use real supported [subagent configuration](https://antigravity.google/docs/subagents/) or session definitions. Do not invent model keys. Each handoff specifies role, phase, reading list, exact writable paths, deliverables and tests. Specialists receive just the context needed for their task.

All paths below are relative to `native/`.

| Writer | Exclusive files |
| --- | --- |
| Neon (xhigh) | `project.yml`, generated project and package lock, `Config/`, `Sources/App/`, `Sources/Core/Models.swift`, `Sources/Core/Contracts.swift`, `Resources/AppIcon.icns`, `Tests/Smoke/` and build scripts plus native ignore rules |
| WebKit-Core · Neon (high) | Other `Sources/Core/` files, `Sources/WebKit/` including host, delegates and weak message handler, `Tests/Core/` and `Tests/WebKit/` |
| Sequoia-UI · Neon (high) | `Sources/DesignSystem/`, `Sources/Chrome/` including BrowserShellView, `Sources/Views/` and `Tests/UI/` |
| Storage-Privacy · Neon (high) | `Sources/Storage/`, `Sources/Privacy/`, `Resources/ContentBlockers/` and `Tests/Storage/` |
| Audio-Media · Neon (high) | `Sources/Music/` including player views, `Resources/Scripts/media-bridge.js` and `Tests/Music/` |
| QA-Perf · Neon (high) | `Tests/Integration/`, `Tests/Fixtures/` and redacted test reports |

The lead wires components in App files. UI owns shell changes, WebKit owns native message handling and Audio owns the script. Route interface changes to the lead. Assign an explicit owner before creating an unlisted path. QA runs checks after integration, never simultaneous project regeneration or formatting across another owner's files.

## Engineering rules

- Swift 6 complete concurrency checking. Main actor for AppKit, UI, WebKit and tab state. Use Sendable values across actors. Keep database work asynchronous and audio callbacks free of locks, allocation and actor hops. Do not suppress diagnostics globally.
- Prefer system APIs and public WebKit features. Keep sandboxing, certificate validation and local signing enabled. Never weaken system security or share a personal profile with tests.
- No Electron, bundled Chromium, telemetry, secrets, hosted databases or paid SDKs. No need for Gemini keys at runtime. Record dependencies and asset provenance in [notices](THIRD_PARTY_NOTICES.md).
- Each phase ends with generation, build, tests, manual evidence where needed, and a stop for review. Distinguish pass, fail, blocked and untested. A zero-test run fails. Show the failed check and a focused regression test for each fix. Do not claim success from screenshots alone.
- Respect the [compatibility matrix](COMPATIBILITY.md) and [measurement protocol](PERFORMANCE.md). Never hide a regression to meet a target. No distribution work, app publication, system-wide settings changes or automatic default-browser registration.
