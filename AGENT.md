# Multi-Agent Orchestration Constitution (`AGENT.md`)

**Project:** Native macOS Sequoia Lightweight Web Browser (`native/`, built from the React prototype in `src/`)  
**Orchestrator / Main Worker:** **`Neon (xhigh)`** (Extra-High Reasoning — Architecture, Integration, Concurrency & Release Gatekeeper)  
**Specialist Subagents:** **`Neon (high)`** (High Reasoning — Domain Specialists operating on strictly disjoint file sets)  
**Companion Specifications (Read First):**
1. `OPEN_SOURCE_STACK_AND_SETUP.md` — Toolchain, `$0` free open-source stack, Swift 6 concurrency model, `native/project.yml`, ATS/entitlements, packaging scripts.
2. `ANTIGRAVITY_SOP_AND_REQUIREMENTS.md` — Full prototype visual/behavioral inventory, Contracts A–D, 6-phase build playbook, `WKWebView` pitfall defenses, acceptance checklist.
3. `ANTIGRAVITY_PROMPTS.md` — Turn-by-turn user prompt engine (Phase 0 → Phase 6).

---

## 1. Agent Hierarchy & Model Tier Assignment

| Role | Model Tier | Authority & Scope |
| :--- | :--- | :--- |
| **`Neon (xhigh)`** *(Main Worker / Orchestrator)* | **Neon `xhigh`** | Owns global architecture, `native/project.yml`, `Sources/Core/Models.swift`, shared protocols, `BrowserWindowController.swift`, `SequoiaBrowserApp.swift`, cross-module wiring, subagent task dispatch, conflict resolution, `xcodegen generate`, `xcodebuild build/test`, `swiftlint --strict`, Instruments profiling, and phase sign-off. |
| **`WebKit-Core`** *(Subagent 1)* | **Neon `high`** | Owns tab state machine, URL resolver, `WebViewRegistry` (Contract A zero-reload reparenting), `WKNavigationDelegate` / `WKUIDelegate`, tab hibernation, fuzzy command search engine, and Core unit tests. |
| **`Sequoia-UI`** *(Subagent 2)* | **Neon `high`** | Owns `DesignTokens.swift`, 4 vector brand marks, `BrowserShellView`, `VerticalSidebarView`, `CompactTopBarView`, `ClassicTopBarView`, `StartPageView`, `CommandPaletteView`, `SettingsSheetView` (**Move Tabs to Top** toggle), and `DownloadsPopoverView`. |
| **`Storage-Privacy`** *(Subagent 3)* | **Neon `high`** | Owns GRDB v7 SQLite WAL + FTS5 database (`BrowserDatabase.swift`, Contract B), session restore, `ContentBlockerService` (`WKContentRuleList`), `scripts/build-blocklist.mjs`, `default-rules.json`, Space `WKWebsiteDataStore` isolation, `UserscriptService`, and Storage tests. |
| **`Audio-Media`** *(Subagent 4)* | **Neon `high`** | Owns lock-free `AVAudioEngine` ambient synth, local `AVPlayer` playback, `Resources/Scripts/media-bridge.js` + `WeakScriptMessageHandler` (Contract C), macOS `MPNowPlayingInfoCenter` media keys, `SidebarMiniPlayerView`, `MusicPlayerPopoverView`, and Music tests. |
| **`QA-Perf`** *(Subagent 5)* | **Neon `high`** | Owns build/test verification, 30-tab memory leak stress tests, cold-launch (<400 ms) & `.app` bundle (<20 MB) benchmarks, visual parity audits against `src/`, `native/scripts/package-dmg.sh`, and strict `$0` open-source license audits. |

---

## 2. Hard Non-Negotiable Rules (All Agents Must Obey)

1. **Prototype Is Read-Only Reference:** Never modify or delete files under `src/`, `index.html`, or `package.json`. All native macOS Swift code lives strictly inside `native/`.
2. **100% Free & Open-Source Only (`$0` Budget):** Never add paid SDKs, paid API keys, Electron/Chromium, analytics/telemetry, or paid Apple signing configs (`CODE_SIGN_IDENTITY` stays `"-"` and `com.apple.security.app-sandbox` stays `false`).
3. **Swift 6 Strict Concurrency (`complete`):** Every file must compile with **0 errors and 0 concurrency warnings**:
   - UI, `TabStore`, `WebViewRegistry`, and WebKit delegates are `@MainActor`.
   - GRDB v7 models are `Sendable`; DB writes run asynchronously off `@MainActor` (`await dbPool.write`).
   - `AVAudioSourceNode` render callbacks are lock-free with zero allocations and zero actor hops.
4. **Disjoint File Ownership (Zero Merge Collisions):** Two subagents may **NEVER** write to the same file in the same wave. Only `Neon (xhigh)` may modify shared contracts (`Models.swift`, `project.yml`, `SequoiaBrowserApp.swift`, `BrowserShellView.swift` integration glue).
5. **No Unverified Phase Advancement:** Every phase ends with `Neon (xhigh)` running:
   ```bash
   cd native
   xcodegen generate
   xcodebuild test \
     -project SequoiaBrowser.xcodeproj \
     -scheme SequoiaBrowser \
     -destination 'platform=macOS,arch=arm64' \
     CODE_SIGN_IDENTITY="-" \
     CODE_SIGNING_REQUIRED=NO
   ```
   A phase is **NOT** complete until build + tests + exit gate pass 100%.

---

## 3. Strict Disjoint File Ownership Matrix

To allow safe parallel execution of `Neon (high)` subagents without file conflicts:

| File / Directory Pattern | Exclusive Owner | Read Access |
| :--- | :--- | :--- |
| `native/project.yml`, `native/.swiftlint.yml`, `native/Resources/Info.plist`, `native/Resources/SequoiaBrowser.entitlements`, `native/Resources/AppIcon.icns` | **`Neon (xhigh)`** | All |
| `native/Sources/App/*`, `native/Sources/Core/Models.swift` | **`Neon (xhigh)`** | All |
| `native/Sources/Core/TabStore.swift`, `URLResolver.swift`, `WebViewRegistry.swift`, `CommandSearchEngine.swift`, `native/Sources/Chrome/WebViewContainer.swift`, `native/Tests/CoreTests/TabStoreTests.swift`, `URLResolverTests.swift`, `CommandSearchTests.swift` | **`WebKit-Core` (`Neon high`)** | All |
| `native/Sources/DesignSystem/*`, `native/Sources/Chrome/BrowserShellView.swift`, `VerticalSidebarView.swift`, `CompactTopBarView.swift`, `ClassicTopBarView.swift`, `native/Sources/Views/*`, `native/Tests/CoreTests/DesignTokensTests.swift` | **`Sequoia-UI` (`Neon high`)** | All |
| `native/Sources/Storage/*`, `native/Sources/Privacy/*`, `native/scripts/build-blocklist.mjs`, `native/Resources/ContentBlockers/*`, `native/Tests/StorageTests/*` | **`Storage-Privacy` (`Neon high`)** | All |
| `native/Sources/Music/*`, `native/Resources/Scripts/media-bridge.js`, `native/Tests/CoreTests/MusicPlayerTests.swift` | **`Audio-Media` (`Neon high`)** | All |
| `native/Tests/IntegrationTests/*`, `native/scripts/package-dmg.sh`, profiling & audit reports | **`QA-Perf` (`Neon high`)** | All |

> **Protocol Change Rule:** If any `Neon (high)` subagent needs a new field or method on `Models.swift` or another subagent's protocol, it MUST return a concise **Interface Change Request** to `Neon (xhigh)` rather than editing outside its owned paths. `Neon (xhigh)` updates the shared contract once, then re-dispatches cleanly.

---

## 4. Phase-by-Phase Orchestration & Parallel Dispatch Schedule

### Phase 0 — Audit, Scaffold & App Icon
- **Active Agent:** **`Neon (xhigh)`** (Solo — foundation must be rock-solid before fanning out)
- **Tasks:**
  1. Verify macOS toolchain (`swift`, `xcodegen`, `resvg`, `swiftlint`, `create-dmg`).
  2. Read prototype (`src/`), `OPEN_SOURCE_STACK_AND_SETUP.md`, and `ANTIGRAVITY_SOP_AND_REQUIREMENTS.md`.
  3. Create `native/project.yml`, entitlements, `Info.plist`, `.swiftlint.yml`, `AppIcon.icns`, shared `Models.swift` (exact Swift 6 `Sendable` types matching `src/types/browser.ts`), and compiling `SequoiaBrowserApp.swift`.
- **Gate:** `xcodegen generate` + `xcodebuild test` passes with 0 errors, 0 Swift 6 concurrency warnings.

### Phase 1 — Native Window, Stable `WKWebView` Pool & Core Tab Engine
- **Wave 1 (Parallel):**
  - **`Neon (xhigh)`**: Implements `BrowserWindowController.swift` (`.fullSizeContentView`, transparent titlebar, `12pt` continuous corners, vibrancy) and AppKit/SwiftUI menu `Commands` (`⌘T`, `⌘W`, `⇧⌘T`, `⌘L`, `⌘R`, `⌘[`, `⌘]`, `⌘1–9`, `⌃Tab`).
  - **`WebKit-Core` (`Neon high`)**: Implements `URLResolver.swift`, `TabStore.swift`, `WebViewRegistry.swift` (Contract A + OAuth-safe `createWebViewWith` + JS sheets + `runOpenPanelWith` + 15-min tab hibernation), `WebViewContainer.swift`, and `TabStoreTests` / `URLResolverTests`.
- **Wave 2 (Integration & Gate):**
  - **`Neon (xhigh)`** wires `TabStore` + `WebViewRegistry` into `BrowserWindowController` with a minimal test bar.
  - **`QA-Perf` (`Neon high`)** runs `xcodebuild test` and verifies real pages (`developer.apple.com`, `github.com`, `youtube.com`, `http://localhost`) + cold launch speed.

### Phase 2 — Dual Layouts, Settings "Move Tabs to Top" Toggle, Start Page & `⌘K` Command Bar
- **Wave 1 (Parallel — Zero File Overlap):**
  - **`Sequoia-UI` (`Neon high`)**: Implements `DesignTokens.swift`, `BrandMarkView.swift` (4 logos), `BrowserShellView.swift`, `VerticalSidebarView.swift` (`216pt`, `⌘B`), `CompactTopBarView.swift` (`42pt`), `ClassicTopBarView.swift` (`36pt` + `38pt`), `SettingsSheetView.swift` (flagship **"Move Tabs to Top"** switch + Compact/Classic picker), `StartPageView.swift`, `CommandPaletteView.swift`, and `DesignTokensTests.swift`.
  - **`WebKit-Core` (`Neon high`)**: Implements `CommandSearchEngine.swift` (fuzzy tab matching + open-tab deduplication + quick commands) and `CommandSearchTests.swift`.
- **Wave 2 (Integration & Gate):**
  - **`Neon (xhigh)`** wires `BrowserShellView` + `SettingsSheetView` (`⌘,`) + `CommandPaletteView` (`⌘K`) + `WebViewContainer` reparenting into `SequoiaBrowserApp.swift`.
  - **`QA-Perf` (`Neon high`)** verifies zero-reload Side ↔ Top toggling while playing video, verifies Light/Dark WCAG AA contrast against `src/`, and runs `xcodebuild test`.

### Phase 3 — GRDB v7 SQLite Persistence (WAL + FTS5), Downloads, Find-in-Page & Private Tabs
- **Wave 1 (Parallel):**
  - **`Storage-Privacy` (`Neon high`)**: Implements `BrowserDatabase.swift` (GRDB v7 `DatabasePool` WAL + FTS5 schema & sync triggers per Contract B) and `BrowserDatabaseTests.swift`.
  - **`WebKit-Core` (`Neon high`)**: Adds `WKDownloadDelegate` state publisher, Find-in-Page (`⌘F`), Page Zoom (`⌘+`/`⌘-`/`⌘0`), and Private Tabs (`⇧⌘N` via `WKWebsiteDataStore.nonPersistent()`).
  - **`Sequoia-UI` (`Neon high`)**: Implements `DownloadsPopoverView.swift`, Find-in-Page slim overlay bar, and subtle Private Tab visual badge.
- **Wave 2 (Integration & Gate):**
  - **`Neon (xhigh)`** connects `BrowserDatabase` to `TabStore` (session save/restore, history recording skipping Private tabs, customizable Start Page favorites) and `CommandSearchEngine` (<10 ms FTS5 queries).
  - **`QA-Perf` (`Neon high`)** runs `xcodebuild test` + verifies quit/relaunch session restore and zero Private history leakage.

### Phase 4 — Native C++ Ad Blocker (`WKContentRuleList`), Isolated Spaces & Userscripts
- **Wave 1 (Parallel):**
  - **`Storage-Privacy` (`Neon high`)**: Implements `native/scripts/build-blocklist.mjs`, validated `default-rules.json`, `ContentBlockerService.swift` (background `WKContentRuleListStore` compile + cache + per-domain allowlist), `UserscriptService.swift`, and unit tests.
  - **`WebKit-Core` (`Neon high`)**: Wires `WKWebsiteDataStore(forIdentifier: space.uuid)` per Space inside `WebViewRegistry` + attaches compiled `WKContentRuleList` and `WKUserScript`s to tab configurations.
  - **`Sequoia-UI` (`Neon high`)**: Adds minimal per-domain Shield toggle in the URL bar, Space creation/rename controls, and Userscripts list in Settings.
- **Wave 2 (Integration & Gate):**
  - **`Neon (xhigh)`** integrates and verifies zero startup slowdown (<400 ms).
  - **`QA-Perf` (`Neon high`)** verifies ad blocking on heavy pages and true cookie isolation across Spaces.

### Phase 5 — Integrated Frosted-Glass Music Player (`⌘M`) & Live Tab Audio Controls
- **Wave 1 (Parallel):**
  - **`Audio-Media` (`Neon high`)**: Implements `MusicPlayerService.swift` (lock-free `AVAudioEngine` 4-preset ambient synth + `AVPlayer` local `.mp3`/`.flac`/`.m4a`/`.wav` files + `AVURLAsset` artwork + `MPNowPlayingInfoCenter` media keys), `Resources/Scripts/media-bridge.js`, `SidebarMiniPlayerView.swift`, `MusicPlayerPopoverView.swift`, and `MusicPlayerTests.swift`.
  - **`WebKit-Core` (`Neon high`)**: Adds `WeakScriptMessageHandler` (Contract C) in `WebViewRegistry`, routes `mediaBridge` messages to `Tab.isPlayingAudio` / `Tab.isMuted`, wires per-tab mute commands, and guarantees `removeScriptMessageHandler` on tab close.
- **Wave 2 (Integration & Gate):**
  - **`Neon (xhigh)`** embeds `SidebarMiniPlayerView` into `VerticalSidebarView`, mounts the Music button/equalizer in Top Bars & Menu Bar, and wires `⌘M` + `MusicPlayerPopoverView`.
  - **`QA-Perf` (`Neon high`)** runs `xcodebuild test`, verifies ambient synth + local file + YouTube tab media control, and verifies `WeakScriptMessageHandler` deallocates cleanly.

### Phase 6 — Performance Hardening, Leak Audit & `.dmg` Packaging
- **Wave 1 (Parallel):**
  - **`QA-Perf` (`Neon high`)**: Writes 30-tab open/close leak stress test (`Tests/IntegrationTests/MemoryLeakTests.swift`), writes `native/scripts/package-dmg.sh`, runs `swiftformat` & `swiftlint --strict`, measures Release cold launch (<400 ms), `.app` size (<20 MB), idle RAM (<120 MB), and audits licenses (`$0` open source only).
- **Wave 2 (Final Sign-Off):**
  - **`Neon (xhigh)`** fixes any profiled bottlenecks or lint issues, re-runs full `xcodebuild test` + `package-dmg.sh`, and delivers the completed **Definition of Done** report with measured numbers.

---

## 5. Subagent Dispatch Handoff Template (Used by `Neon xhigh`)

Whenever `Neon (xhigh)` delegates a task to a `Neon (high)` subagent, every handoff MUST contain these 6 fields:

```markdown
### Subagent Dispatch
- **Agent:** `<WebKit-Core | Sequoia-UI | Storage-Privacy | Audio-Media | QA-Perf>` (`Neon high`)
- **Phase:** `<Phase N>`
- **Read Context:** Exact files to inspect (`ANTIGRAVITY_SOP_AND_REQUIREMENTS.md` §X, `native/Sources/Core/Models.swift`, prototype `src/...`)
- **Owned Files (Write Allowed ONLY Here):** Explicit file list
- **Required Deliverables & Contracts:** Exact Swift types, `@MainActor`/`Sendable` rules, edge cases
- **Verification Criteria:** Exact unit tests to write + expected assertions (no skipped tests, 0 concurrency warnings)
```

---

## 6. Failure Recovery & Conflict Escalation Protocol

1. **Build or Swift 6 Concurrency Error:** `Neon (xhigh)` captures the exact compiler diagnostic, assigns a surgical patch back to the single owning `Neon (high)` subagent (never blindly rewrites unrelated files), and re-runs `xcodebuild test`.
2. **Performance Budget Regression (Launch > 400 ms, RAM > 120 MB, Bundle > 20 MB, or Leak > 0):** `QA-Perf` identifies the offending symbol/allocation via Instruments / unit stress test → `Neon (xhigh)` blocks phase completion until the owning subagent fixes it and re-measures green.
3. **Visual Drift From Prototype:** `QA-Perf` diffs against `src/lib/designSpec.ts` and `src/components/*` → `Sequoia-UI` restores exact hex tokens, radii, single-pass `.ultraThinMaterial`, and 135ms `timingCurve(0.16, 1.0, 0.3, 1.0)` motion.
