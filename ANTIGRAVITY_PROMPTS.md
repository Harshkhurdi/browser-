# Antigravity Phased Prompt Engine

Copy and paste **one prompt at a time** into Antigravity inside this repository.  
Every prompt activates **`AGENT.md`** (`Neon (xhigh)` as Main Worker/Orchestrator + `Neon (high)` Specialist Subagents with disjoint file ownership), enforcing **strict scope, `$0` free open-source software, automated tests, and a hard STOP gate** at the end of every phase.

---

## Before You Paste Prompt 0 (One-Time Check on Your M4 MacBook Air)

Run this once in macOS Terminal:
```bash
xcode-select -p && swift --version
brew install xcodegen swiftformat swiftlint resvg create-dmg hyperfine gh
```
*(Optional: If you already chose your favorite logo & color palette in the prototype's **Design Lab**, click **Export Design Spec** and place `design-spec.json` and `<logo>-icon.svg` in the repo root before starting.)*

---

## Prompt 0 — Phase 0: Audit Prototype, Scaffold Native Project & Generate Icon

```text
You are `Neon (xhigh)` acting as the Main Worker and Orchestrator following `AGENT.md` strictly. You are building a lightweight, blazing-fast native macOS Sequoia web browser in Swift 6 + SwiftUI + AppKit + WebKit (WKWebView) on Apple Silicon (arm64, 16 GB RAM, $0 strictly free open-source stack).

PHASE 0 GOAL (Solo Orchestrator Scaffolding — Do NOT dispatch subagents or implement browser features yet):
1. Carefully read `AGENT.md`, `OPEN_SOURCE_STACK_AND_SETUP.md`, `ANTIGRAVITY_SOP_AND_REQUIREMENTS.md`, and inspect the read-only React prototype under `src/` (`src/lib/designSpec.ts`, `src/lib/browserEngine.ts`, `src/lib/musicPlayer.ts`, `src/components/*`).
2. Verify the local environment (`swift --version`, `xcodegen --version`, `resvg --version`, `swiftlint --version`).
3. Create the native Swift project structure inside `native/` (keeping the existing React prototype untouched for visual reference):
   - `native/project.yml` using the exact XcodeGen spec in `OPEN_SOURCE_STACK_AND_SETUP.md` §5:
     - macOS 15.0+, arm64, Swift 6.0, `SWIFT_STRICT_CONCURRENCY: complete`
     - `GRDB.swift` from `"7.0.0"` (the ONLY external SPM dependency for MVP)
     - `CODE_SIGN_IDENTITY: "-"`, `com.apple.security.app-sandbox: false`, `NSAllowsArbitraryLoads: true`, and `http`/`https` `CFBundleURLTypes`
   - `native/.swiftlint.yml` and clean folder stubs (`Sources/`, `Resources/`, `Tests/`).
   - Convert the prototype's default SVG icon (`prism-slash`, or any exported `*-icon.svg` in repo root) into `native/Resources/AppIcon.icns` using `resvg` and `iconutil`.
   - Create a minimal compiling `SequoiaBrowserApp.swift` entry point and 1 smoke test in `Tests/`.
4. Run `xcodegen generate`, compile with `xcodebuild`, and run unit tests.

HARD GATE & RULES:
- Strictly $0 free & open-source dependencies only.
- Zero build errors and zero Swift 6 strict-concurrency warnings.
- Summarize what you verified and STOP here so I can review before Phase 1.
```

---

## Prompt 1 — Phase 1: Native Sequoia Window, Stable `WKWebView` Pool & Core Tab Engine

```text
Proceed to PHASE 1 ONLY from `ANTIGRAVITY_SOP_AND_REQUIREMENTS.md` and `AGENT.md`. Do NOT build Settings, Command Bar, or Music Player yet.

ORCHESTRATION PLAN (`AGENT.md` §4):
- `Neon (xhigh)` owns `BrowserWindowController.swift`, `Models.swift`, menu `Commands`, and final wiring.
- Dispatch `WebKit-Core` (`Neon high`) in parallel for `URLResolver.swift`, `TabStore.swift`, `WebViewRegistry.swift`, `WebViewContainer.swift`, and Core unit tests.
- Dispatch `QA-Perf` (`Neon high`) at Wave 2 to run `xcodebuild test` and verify real website loading + cold launch.

PHASE 1 GOAL (Core Fast Browsing Engine):
1. Implement `Sources/App/BrowserWindowController.swift`:
   - Full-size transparent titlebar (`NSWindow.StyleMask.fullSizeContentView`, `titlebarAppearsTransparent = true`), `12pt` continuous window corners, crisp hairline border, and `NSVisualEffectView` backing.
2. Implement `Sources/Core/Models.swift`, `URLResolver.swift`, and `TabStore.swift` (`@MainActor @Observable`):
   - Exact tab behaviors from `src/lib/browserEngine.ts`: create tab, switch tab, close tab (selects nearest neighbor; closing the last tab automatically spawns a fresh Start Page tab), reopen last closed tab (`⇧⌘T`, 25-item stack), pin/unpin (pinned tabs always stay ordered ahead of unpinned tabs), drag-and-drop reorder within pin groups, and per-tab history.
3. Implement `Sources/Core/WebViewRegistry.swift` + `Sources/Chrome/WebViewContainer.swift` (Contract A):
   - Maintain a stable `[UUID: WKWebView]` registry so `WKWebView` instances are NEVER destroyed or recreated on tab switches or view layout changes.
   - Implement `WKNavigationDelegate` (URL, title, progress, HTTPS state) and `WKUIDelegate` (OAuth-safe `createWebViewWith` preserving the passed `WKWebViewConfiguration`, native JS `alert`/`confirm`/`prompt`, `runOpenPanelWith`, fullscreen video, native trackpad back/forward swipe gestures).
   - Implement lightweight background tab hibernation (unpinned inactive tabs idle >15 min and not playing audio release their `WKWebView` and seamlessly reload when clicked).
4. Wire core AppKit/SwiftUI menu shortcuts: `⌘T`, `⌘W`, `⇧⌘T`, `⌘L`, `⌘R`, `⇧⌘R`, `⌘[`, `⌘]`, `⌘1`–`⌘9`, `⌃Tab`.
5. Build a minimal temporary toolbar so Phase 1 can be interactively tested right now.
6. Port all unit tests from `src/lib/browserEngine.test.ts` into `Tests/CoreTests/TabStoreTests.swift` and `URLResolverTests.swift`, plus tests for reopen-closed-tab and hibernation state transitions.

TESTING & EXIT GATE:
- Run `xcodegen generate`, build with 0 errors & 0 Swift 6 concurrency warnings, and run all unit tests (`xcodebuild test`).
- Verify real websites load cleanly (`https://developer.apple.com`, `https://github.com`, `https://youtube.com`, and `http://localhost`).
- Report test results and cold launch observation, then STOP for my review before Phase 2.
```

---

## Prompt 2 — Phase 2: Dual Tab Layouts, Settings "Move Tabs to Top" Toggle, Start Page & `⌘K` Command Bar

```text
Proceed to PHASE 2 ONLY from `ANTIGRAVITY_SOP_AND_REQUIREMENTS.md` and `AGENT.md`. Preserve 100% of Phase 1's working `WKWebView` engine and passing tests.

ORCHESTRATION PLAN (`AGENT.md` §4):
- Wave 1 (Parallel, Disjoint Files): Dispatch `Sequoia-UI` (`Neon high`) for `DesignTokens`, `BrandMarkView`, all 3 chrome layouts, `SettingsSheetView` ("Move Tabs to Top"), `StartPageView`, and `CommandPaletteView`; in parallel dispatch `WebKit-Core` (`Neon high`) for `CommandSearchEngine` + tests.
- Wave 2: `Neon (xhigh)` integrates cleanly; `QA-Perf` (`Neon high`) verifies zero-reload Side <-> Top toggling, Light/Dark contrast parity against `src/`, and `xcodebuild test`.

PHASE 2 GOAL (Exact Prototype UI Fidelity & Signature Side <-> Top Feature):
1. Implement `Sources/DesignSystem/DesignTokens.swift` and `BrandMarkView.swift`:
   - Exact Light & Dark hex tokens, all 5 palettes (`Pure Monochrome`, `macOS Blue`, `Obsidian Cyan`, `Warm Titanium`, `Forest Emerald`), 3 vibrancy levels (`.ultraThinMaterial`, `.thinMaterial`, `.regularMaterial`), 3 corner precision presets (`Crisp 6pt`, `Native 10pt`, `Soft 14pt`), 135ms `timingCurve(0.16, 1.0, 0.3, 1.0)` curve, and all 4 vector logo shapes (`Prism Slash`, `Kinetic Arc`, `Velo Monolith`, `Pure Aperture`) from `src/lib/designSpec.ts` and `src/components/BrandLogo.tsx`.
2. Implement `Sources/Chrome/BrowserShellView.swift` + all 3 chrome layouts matching `src/components/BrowserChrome.tsx`:
   - `VerticalSidebarView` (`216pt`, collapsible via `⌘B` into a slim `40pt` top bar, adaptive 1/2/3-col pinned grid, hover pin/close, drag-and-drop reorder, bottom Spaces dots + 15pt mono logo + Settings gear).
   - `CompactTopBarView` (`42pt` single translucent row merging traffic lights, 15pt mono logo, nav buttons, compact inline URL pill, scrollable tabs, `+`, Settings gear).
   - `ClassicTopBarView` (`36pt` top tab strip + `38pt` centered URL toolbar).
   - CRITICAL (Contract A): Ensure `WebViewContainer` reparents the exact live `WKWebView` from `WebViewRegistry` with ZERO page reloads when toggling layouts!
3. Implement `Sources/Views/SettingsSheetView.swift` (`⌘,` + Settings gear + Menu Bar `Settings…`) matching `src/components/BrowserSettingsModal.tsx`:
   - Prominent **"Move Tabs to Top"** toggle switch + **Side Bar / Top Bar** buttons + **Top Bar Style (`Compact` / `Classic`)** picker remembering `preferredTopLayout`.
   - New Tab Trigger (`Start Page` / `Command Bar`), Appearance (`System` / `Light` / `Dark`), Start Page Clock toggle, Palette/Vibrancy/Radius/Logo selectors, and Default Free Search Engine selector.
4. Implement `Sources/Views/StartPageView.swift` (zero-clutter 600pt layout: 52pt brand squircle, optional 36pt light tabular clock, glass URL bar, single row of 6 customizable favorite tiles) and `Sources/Views/CommandPaletteView.swift` (`⌘K` 560pt Spotlight overlay with fuzzy open-tab matching, open-tab deduplication, direct URL/search, keyboard `↑`/`↓`/`Enter`/`Esc`, and quick commands).
5. Port unit tests from `src/lib/designSpec.test.ts` (including `toggleTabPosition` and `CommandSearchEngine` deduplication tests).

TESTING & EXIT GATE:
- Run all unit tests (`xcodebuild test`) — 100% must pass with 0 Swift 6 concurrency warnings.
- Explicitly verify the signature journey: load a webpage (e.g., playing video or scrolled docs page), open Settings (`⌘,`), flip **"Move Tabs to Top"** ON → switch Compact ↔ Classic → flip OFF back to Side Bar — confirm ZERO page reloads and ZERO lost tabs in both Light Mode and Dark Mode.
- Report results and STOP for my review before Phase 3.
```

---

## Prompt 3 — Phase 3: GRDB v7 SQLite Persistence (WAL + FTS5), Session Restore, Downloads, Find-in-Page & Private Tabs

```text
Proceed to PHASE 3 ONLY from `ANTIGRAVITY_SOP_AND_REQUIREMENTS.md` and `AGENT.md`. Do NOT break any Phase 1–2 features or layout switching.

ORCHESTRATION PLAN (`AGENT.md` §4):
- Wave 1 (Parallel, Disjoint Files): Dispatch `Storage-Privacy` (`Neon high`) for GRDB v7 WAL+FTS5 `BrowserDatabase` + tests; `WebKit-Core` (`Neon high`) for `WKDownloadDelegate`, Find-in-Page (`⌘F`), Zoom, and Private Tabs (`⇧⌘N`); `Sequoia-UI` (`Neon high`) for `DownloadsPopoverView`, Find bar, and Private indicator.
- Wave 2: `Neon (xhigh)` wires DB + session restore + FTS5 search; `QA-Perf` (`Neon high`) verifies `xcodebuild test`, relaunch restore, and zero Private history leakage.

PHASE 3 GOAL (Daily-Driver Persistence & Controls):
1. Implement `Sources/Storage/BrowserDatabase.swift` using `GRDB.swift` v7 `DatabasePool` (WAL mode) with the exact SQL schema & FTS5 sync triggers from Contract B (`spaces`, `saved_tabs`, `history_entries`, `history_fts`, `bookmarks`, `downloads`).
   - All database writes MUST run asynchronously off `@MainActor` (`await dbPool.write`) so UI frames never stutter.
   - All record structs MUST conform to `Sendable`.
2. Wire live persistence:
   - Automatic history recording on page commit (strictly disabled for Private tabs!).
   - Bookmarks (`⌘D`) + customizable Start Page pinned favorite tiles (add/edit/remove/reorder).
   - Full crash-safe Session Restore on launch (reopens Spaces, pinned tabs, open tabs, and active tab cleanly; only loads active tab's `WKWebView` immediately so cold launch stays <400 ms!).
3. Upgrade `CommandSearchEngine` (`⌘K`) to combine in-memory open tabs with sub-10ms GRDB FTS5 prefix search across History and Bookmarks.
4. Implement daily-driver controls:
   - `WKDownloadDelegate` + clean frosted `DownloadsPopoverView` (live progress bar, cancel, "Show in Finder", open file, saves to `~/Downloads`).
   - Find-in-Page (`⌘F`) using native `WKWebView.find(_:configuration:)` with next/prev match counter.
   - Page Zoom (`⌘+`, `⌘-`, `⌘0`) using `WKWebView.pageZoom`.
   - Private / Incognito Tabs (`⇧⌘N`) using `WKWebsiteDataStore.nonPersistent()` with subtle visual Private indicator.
5. Write `Tests/StorageTests/BrowserDatabaseTests.swift` testing migrations, FTS5 search latency/accuracy, session save/restore, and Private tab zero-history guarantee.

TESTING & EXIT GATE:
- Run all unit tests (`xcodebuild test`) — 100% must pass.
- Verify quit & relaunch restores tabs/Spaces cleanly, `⌘K` finds saved history via FTS5, downloads write cleanly to `~/Downloads`, and Private tabs leave 0 rows in SQLite.
- Report results and STOP for my review before Phase 4.
```

---

## Prompt 4 — Phase 4: Native C++ Ad & Tracker Blocker (`WKContentRuleList`), Isolated Spaces & Userscripts

```text
Proceed to PHASE 4 ONLY from `ANTIGRAVITY_SOP_AND_REQUIREMENTS.md` and `AGENT.md`.

ORCHESTRATION PLAN (`AGENT.md` §4):
- Wave 1 (Parallel, Disjoint Files): Dispatch `Storage-Privacy` (`Neon high`) for `build-blocklist.mjs`, `default-rules.json`, `ContentBlockerService`, and `UserscriptService`; `WebKit-Core` (`Neon high`) for per-Space `WKWebsiteDataStore(forIdentifier:)` and rule/script attachment; `Sequoia-UI` (`Neon high`) for Shield toggle, Space manager, and Userscripts UI.
- Wave 2: `Neon (xhigh)` integrates; `QA-Perf` (`Neon high`) verifies ad blocking, Space cookie isolation, and `xcodebuild test`.

PHASE 4 GOAL (Speed, Privacy & Multi-Space Isolation):
1. Build `scripts/build-blocklist.mjs` (free open-source Node script using `@adguard/safari-converter-lib`) to convert EasyList + EasyPrivacy + Peter Lowe's list into a WebKit-safe, ASCII-validated `native/Resources/ContentBlockers/default-rules.json` (capped safely below Apple's 150,000-rule limit). Commit a compact validated fallback `default-rules.json` so offline builds always work.
2. Implement `Sources/Privacy/ContentBlockerService.swift`:
   - Compile and cache the JSON rule list asynchronously in a background `Task` via `WKContentRuleListStore` so startup stays <400 ms.
   - Attach the compiled `WKContentRuleList` to every tab's `WKUserContentController` by default.
   - Add a crisp per-domain Shield toggle in the URL bar / Settings (`Shields On` / `Paused for this site`) persisted in SQLite/UserDefaults.
3. Implement true Isolated Spaces:
   - Each Space (`Engineering`, `Design`, `Reading` + user-added Spaces) gets its own persistent `WKWebsiteDataStore(forIdentifier: space.uuid)` so cookies, localStorage, and logins stay strictly isolated between Spaces.
   - Allow creating, renaming, and switching Spaces cleanly from the sidebar footer and Settings.
4. Implement `Sources/Privacy/UserscriptService.swift`:
   - Free local JS/CSS userscript injection per domain via `WKUserScript` (configurable in Settings).
5. Add unit tests verifying rule JSON validity, per-domain allowlist matching, and distinct `WKWebsiteDataStore` identifiers per Space.

TESTING & EXIT GATE:
- Run all unit tests (`xcodebuild test`) — 100% must pass with 0 Swift 6 warnings.
- Verify `WKContentRuleListStore` compiles `default-rules.json` with zero errors, ads/trackers are blocked on test pages, per-site pause works, and two Spaces do not share cookies.
- Report results and STOP for my review before Phase 5.
```

---

## Prompt 5 — Phase 5: Integrated Frosted-Glass Music Player (`⌘M`) & Live Tab Audio Controls

```text
Proceed to PHASE 5 ONLY from `ANTIGRAVITY_SOP_AND_REQUIREMENTS.md` and `AGENT.md`. Match the exact aesthetic and calm restraint of `src/components/MusicPlayerPopover.tsx`, `src/lib/musicPlayer.ts`, and `src/lib/audioSynth.ts`.

ORCHESTRATION PLAN (`AGENT.md` §4):
- Wave 1 (Parallel, Disjoint Files): Dispatch `Audio-Media` (`Neon high`) for lock-free `AVAudioEngine` synth, `AVPlayer` local files, `media-bridge.js`, `MPNowPlayingInfoCenter`, `SidebarMiniPlayerView`, `MusicPlayerPopoverView`, and `MusicPlayerTests`; in parallel dispatch `WebKit-Core` (`Neon high`) for `WeakScriptMessageHandler` tab media routing & clean teardown.
- Wave 2: `Neon (xhigh)` wires `⌘M`, Sidebar mini-player, and Top Bar music trigger; `QA-Perf` (`Neon high`) verifies all 3 audio sources, zero leaks, Light/Dark contrast, and `xcodebuild test`.

PHASE 5 GOAL (Beautiful Native Music Player & Tab Media Controls):
1. Implement `Sources/Music/MusicPlayerService.swift` supporting 3 free sources seamlessly:
   - **Built-in Ambient Focus Synth (`AVAudioEngine` + `AVAudioSourceNode` + `AVAudioUnitEQ` low-pass):** Exact 4 presets from `src/lib/musicPlayer.ts` (*Glass Horizon* Dmaj9, *Alabaster Light* Gmaj7, *Optical Drift* Cmaj9, *Midnight Silk* Fm7). CRITICAL: audio render callback MUST be lock-free with zero Swift allocations and zero `@MainActor` calls!
   - **Local Audio Files (`AVPlayer`):** Let the user add local `.mp3`, `.m4a`, `.flac`, `.wav` files via `NSOpenPanel` (`UTType.audio`) and extract title/artist/album/artwork via `AVURLAsset`.
   - **WebKit Tab Media Bridge (`Resources/Scripts/media-bridge.js` + `WeakScriptMessageHandler` per Contract C):** Observe `<audio>`/`<video>` playback and `navigator.mediaSession` in open tabs so live YouTube/SoundCloud/Bandcamp tabs display animated 3-bar equalizer indicators on their tabs, support 1-click per-tab mute, and can be controlled directly inside the Music Player!
   - Explicitly unregister `mediaBridge` script handlers in `WebViewRegistry.destroy(tabId:)` to guarantee 0 retain cycles.
2. Wire macOS `MPNowPlayingInfoCenter` and `MPRemoteCommandCenter` so MacBook keyboard media keys (`F7`/`F8`/`F9`) control playback cleanly.
3. Build `Sources/Music/SidebarMiniPlayerView.swift` (frosted compact Now Playing card above Spaces in Vertical Sidebar) and `Sources/Music/MusicPlayerPopoverView.swift` (`⌘M`, also triggered by a subtle Music icon/equalizer button in Compact Top Bar, Classic Top Bar, collapsed sidebar, and macOS Menu Bar).
   - Ensure high-contrast Play/Pause button foreground across all 5 palettes in both Light and Dark Mode.
4. Port unit tests from `src/lib/musicPlayer.test.ts` into `Tests/CoreTests/MusicPlayerTests.swift` plus tests verifying `WeakScriptMessageHandler` deallocation.

TESTING & EXIT GATE:
- Run all unit tests (`xcodebuild test`) — 100% must pass.
- Verify: (a) built-in ambient synth plays smoothly with zero crackles, (b) local audio file playback works, (c) playing a YouTube video shows the animated audio equalizer on its tab and can be muted/paused from the tab and Music Player, and (d) Light & Dark modes look crisp in both Side Bar and Top Bar layouts.
- Report results and STOP for my review before Phase 6.
```

---

## Prompt 6 — Phase 6: Performance Profiling, Memory Leak Audit, Ad-Hoc Signing & `.dmg` Packaging

```text
Proceed to PHASE 6 (Final Hardening & Packaging) from `OPEN_SOURCE_STACK_AND_SETUP.md`, `ANTIGRAVITY_SOP_AND_REQUIREMENTS.md`, and `AGENT.md`.

ORCHESTRATION PLAN (`AGENT.md`):
- Wave 1 (Audit & Packaging): Dispatch `QA-Perf` (`Neon high`) to run `swiftformat native/`, `swiftlint --strict`, full `xcodebuild test`, cold-launch benchmark, `.app` bundle size check, 30-tab memory/leak audit, `$0` dependency license check, and `native/scripts/package-dmg.sh`.
- Wave 2 (Remediation & Sign-Off): If `QA-Perf` reports any lint warning, test failure, leak, or budget regression, `Neon (xhigh)` routes a surgical fix strictly to the owning `Neon (high)` subagent, re-runs `xcodebuild test` + `package-dmg.sh`, and delivers the final **Definition of Done** report.

PHASE 6 GOAL (Production-Ready Speed, Zero Leaks & Distributable `.dmg`):
1. Run `swiftformat native/` and `swiftlint --strict` inside `native/` and fix every warning or error.
2. Run the complete unit test suite (`xcodebuild test -project native/SequoiaBrowser.xcodeproj -scheme SequoiaBrowser -destination 'platform=macOS,arch=arm64' CODE_SIGN_IDENTITY="-" CODE_SIGNING_REQUIRED=NO`) and confirm 100% pass rate.
3. Audit & benchmark against every strict budget on Apple Silicon (`arm64`):
   - **Cold Launch:** Measure Release binary launch time (target **< 400 ms**). Eliminate any synchronous disk/network work on launch if over budget.
   - **Bundle Size:** Build Release `arm64` `.app` and verify `du -sh` is **< 20 MB**.
   - **Memory & Leak Audit:** Verify idle RAM (<120 MB) and run an automated/scripted 30-tab open/close stress check proving **0 retained `WKWebView` or `WKScriptMessageHandler` leaks** and confirming background tab hibernation works cleanly.
   - **License & $0 Audit:** Confirm `native/project.yml` / `Package.resolved` contains ONLY free open-source dependencies (`GRDB.swift` MIT, etc.) with zero paid SDKs or analytics.
4. Create `native/scripts/package-dmg.sh` (from `OPEN_SOURCE_STACK_AND_SETUP.md` §7) to:
   - Build optimized `Release` (`arm64`) `.app`
   - Ad-hoc sign cleanly (`codesign --force --deep --sign -`)
   - Package `native/build/SequoiaBrowser-arm64.dmg` with `create-dmg`
5. Run `native/scripts/package-dmg.sh` and print the final filled-in **Definition of Done** checklist from `ANTIGRAVITY_SOP_AND_REQUIREMENTS.md` §5 with real measured numbers (launch ms, `.app` MB, idle RAM MB, test count).
```

---

## Utility Prompts (Use Anytime Between Phases If Needed)

### Utility A — Surgical Bug-Fix Prompt (When a Test Fails or Something Glitches)
```text
Act as `Neon (xhigh)` following `AGENT.md`. Before moving to the next phase, fix this specific issue without rewriting unrelated working modules or breaking any existing tests:

[PASTE ERROR MESSAGE, TEST FAILURE, OR BUG DESCRIPTION HERE]

Requirements:
1. Identify the root cause first and explain it in 2 sentences.
2. Route the minimal surgical fix strictly to the single owning `Neon (high)` subagent per the File Ownership Matrix in `AGENT.md` (respecting Swift 6 strict concurrency and Contract A–D in `ANTIGRAVITY_SOP_AND_REQUIREMENTS.md`).
3. Add or update a unit test that reproduces and locks down this fix.
4. Have `QA-Perf` (`Neon high`) re-run `xcodebuild test -project native/SequoiaBrowser.xcodeproj -scheme SequoiaBrowser -destination 'platform=macOS,arch=arm64' CODE_SIGN_IDENTITY="-" CODE_SIGNING_REQUIRED=NO` and confirm 100% pass with 0 new warnings, then STOP.
```

### Utility B — Visual Parity & Polish Audit Prompt (Compare Native App vs. Prototype)
```text
Act as `Neon (xhigh)` following `AGENT.md`. Dispatch `Sequoia-UI` (`Neon high`) and `QA-Perf` (`Neon high`) to audit the current native SwiftUI app strictly against the React prototype in `src/` (`src/lib/designSpec.ts`, `src/components/BrowserChrome.tsx`, `src/components/StartPageView.tsx`, `src/components/BrowserSettingsModal.tsx`, `src/components/CommandPalette.tsx`, `src/components/MusicPlayerPopover.tsx`):

Check and fix any discrepancies in:
1. Spacing, alignment, and truncation (single-line tabs/buttons, adaptive 1/2/3-col pinned grid, zero clipped text).
2. Light Mode and Dark Mode contrast (WCAG AA across frosted glass surfaces, Play button contrast across all 5 palettes).
3. Vibrancy layering (single native SwiftUI material pass on chrome + Start Page only; zero double-blur over web pages).
4. Snappy 135ms `timingCurve(0.16, 1.0, 0.3, 1.0)` transitions (no slow spring bounce).

Re-build and re-run `xcodebuild test -project native/SequoiaBrowser.xcodeproj -scheme SequoiaBrowser -destination 'platform=macOS,arch=arm64' CODE_SIGN_IDENTITY="-" CODE_SIGNING_REQUIRED=NO` after fixes, then STOP.
```
