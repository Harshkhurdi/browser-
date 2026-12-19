# Antigravity SOP & Complete Product Requirements Document (PRD)

**Target Product:** Native macOS Sequoia Lightweight Web Browser (`native/`)  
**Authoritative Prototype:** This repository (`Sequoia Browser Lab` — inspect `src/`, `AGENT.md`, and `OPEN_SOURCE_STACK_AND_SETUP.md`)  
**Orchestration:** `Neon (xhigh)` Main Worker/Orchestrator + `Neon (high)` Specialist Subagents (see `AGENT.md`)  
**Chosen Stack:** Swift 6 (`complete` strict concurrency) · SwiftUI · AppKit · WebKit (`WKWebView`) · GRDB.swift v7 (SQLite WAL + FTS5) · AVFoundation · MediaPlayer  
**Target Machine:** Apple M4 MacBook Air (fanless, 16 GB RAM, `arm64`), macOS Sequoia 15.6+  
**Hard Rule:** **100% Free & Open-Source Only ($0 spend).** Never add Electron, Chromium, paid SDKs, paid APIs, paid signing requirements, or telemetry.

---

## 1. Mission, Performance Budgets & Non-Negotiable Constraints

You (Antigravity) are converting the interactive UI prototype in this repository into a **blazing-fast, lightweight, daily-driver native macOS web browser**. The user specifically chose this prototype's exact minimalist aesthetic (precision and calm restraint of Apple Safari, Linear, and Raycast) and its signature interactive features.

### Strict Performance & Quality Budgets

| Metric | Target | Enforcement Rule |
| :--- | :--- | :--- |
| **Cold Launch to Interactive Window** | **< 400 ms** | Defer ad-blocker compilation & non-active tab restoration off the launch critical path |
| **Compiled `.app` Bundle Size** | **< 20 MB** | Rely on built-in macOS WebKit, SwiftUI, AppKit, AVFoundation, SF Symbols; only 1 core SPM package (`GRDB.swift` v7) |
| **Idle Memory (Start Page + 1 Tab)** | **< 120 MB** | Lazy `WKWebView` instantiation + automatic hibernation of idle background tabs |
| **Tab Switch Latency** | **< 16 ms** (1 frame) | Never recreate `WKWebView` on tab switch; swap mounted view from `WebViewRegistry` |
| **Side ↔ Top Layout Toggle** | **< 150 ms, 0 Reloads** | Keep live `WKWebView` instances intact in `WebViewRegistry` when toggling Side ↔ Top in Settings |
| **UI Animation Curve** | **135 ms ease-out** | `Animation.timingCurve(0.16, 1.0, 0.3, 1.0, duration: 0.135)` — zero sluggish springs |
| **`⌘K` Command Bar Search** | **< 10 ms** | In-memory open-tab fuzzy match + SQLite FTS5 prefix index |
| **Memory Leaks (30 Open/Close Tabs)** | **0 retained `WKWebView`s** | Use `WeakScriptMessageHandler` and explicit teardown on tab close |

---

## 2. Complete Specification of Everything in This Prototype

Before writing Swift code, read the files in `src/` and preserve **every visual token, geometry detail, and interaction rule** documented below.

### 2.1 Visual Design Tokens (Exact Parity with `src/lib/designSpec.ts`)

- **Window Shell:** `12pt` continuous corner radius (`NSWindow.StyleMask.fullSizeContentView`, `titlebarAppearsTransparent = true`), crisp `1px` hairline border (`rgba(255,255,255,0.13)` Dark / `rgba(0,0,0,0.14)` Light) + subtle inner top highlight.
- **Typography:**
  - UI Body: SF Pro Text (`12pt–14.5pt`, medium weight for tabs & buttons)
  - Display Headings & Start Page Clock: SF Pro Display (`36pt` Light `.monospacedDigit()` for clock)
  - URLs, Shortcut Hints (`⌘K`, `⌘,`, `⌘M`), Timestamps, Durations: SF Mono (`10.5pt–12pt`, `.monospacedDigit()`)
- **Glass Vibrancy Presets:**

| Preset | SwiftUI Material | AppKit `NSVisualEffectView.Material` | Dark Chrome Tint | Light Chrome Tint |
| :--- | :--- | :--- | :--- | :--- |
| `ultra-thin` *(Default)* | `.ultraThinMaterial` | `.hudWindow` | `rgba(18, 19, 24, 0.48)` | `rgba(246, 247, 250, 0.56)` |
| `thin` | `.thinMaterial` | `.sidebar` | `rgba(20, 21, 26, 0.68)` | `rgba(242, 244, 247, 0.74)` |
| `solid-minimal` | `.regularMaterial` | `.windowBackground` | `rgba(20, 21, 25, 0.92)` | `rgba(242, 243, 246, 0.94)` |

> **Compositing Rule:** Apply vibrancy **only** to the browser chrome (sidebar / top bar) and the Start Page viewport—never double-stack blur over opaque `WKWebView` web pages.

- **5 Curated Color Palettes:**

| Palette ID | Name | Dark Accent | Dark Soft Tint | Light Accent | Light Soft Tint | App Squircle Gradient |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `monochrome` *(Default)* | Pure Monochrome | `#E4E4E7` | `rgba(255,255,255,0.12)` | `#18181B` | `rgba(24,24,27,0.08)` | `#27272A` → `#111113` |
| `macos-blue` | macOS Blue | `#0A84FF` | `rgba(10,132,255,0.18)` | `#007AFF` | `rgba(0,122,255,0.12)` | `#1D6FF2` → `#0A47B5` |
| `obsidian-cyan` | Obsidian Cyan | `#22D3EE` | `rgba(34,211,238,0.16)` | `#0891B2` | `rgba(8,145,178,0.12)` | `#111827` → `#090D16` |
| `warm-titanium` | Warm Titanium | `#D6C7B8` | `rgba(214,199,184,0.16)` | `#736254` | `rgba(115,98,84,0.12)` | `#5C5248` → `#332D27` |
| `emerald` | Forest Emerald | `#34D399` | `rgba(52,211,153,0.16)` | `#059669` | `rgba(5,150,105,0.12)` | `#106B52` → `#083D2E` |

- **3 Corner Precision Presets (Nested Radius Math: `inner = outer - padding`):**
  - `crisp`: Outer `6pt`, Inner `4pt`
  - `native` *(Default)*: Outer `10pt`, Inner `7pt`
  - `soft`: Outer `14pt`, Inner `10pt`

- **4 Original Vector Brand Marks (`viewBox="0 0 100 100"`, `src/components/BrandLogo.tsx`):**
  1. **Prism Slash (`prism-slash`):** Two crisp diagonal light-glass planes (`M44 24L77 24L56 76L23 76Z` @ 96% opacity + `M59 41L83 41L69 76L45 76Z` @ 38% opacity).
  2. **Kinetic Arc (`kinetic-arc`):** Open geometric ring (`M68.5 31.5 A26 26 0 1 0 76 50`, stroke `9.5`, round cap) + sharp forward notch (`M56 30L77 30L66.5 49Z` @ 94%).
  3. **Velo Monolith (`velo-monolith`):** Folded chevron ribbon (`M25 28L46 28L58 73L37 73Z` @ 96% + `M54 28L75 28L58 73L46 50Z` @ 44%).
  4. **Pure Aperture (`pure-aperture`):** Minimal optical lens (`circle(50,50,r=24)` stroke `8.5` + `M50 26L61 44H39Z` @ 28% + center `circle(50,50,r=7)`).
  - Rendered in 3 variants: **macOS Squircle** (App Icon + Start Page `52pt`), **Mark**, and **16pt Monochrome** (toolbar/sidebar/menu bar).

### 2.2 Prototype Components & Behavioral Rules to Preserve Exactly

1. **Settings Sheet (`src/components/BrowserSettingsModal.tsx`) — Signature "Move Tabs to Top" Feature:**
   - Width `440pt`, frosted glass sheet centered inside the window (also accessible via `⌘,`, chrome Settings gear icon, and macOS Menu Bar `Settings…`).
   - **Primary Control:** **"Move Tabs to Top"** toggle switch + side-by-side **Side Bar** / **Top Bar** visual selector buttons.
   - Tracks `preferredTopLayout: 'compact-top' | 'classic-top'` (default `'compact-top'`).
   - When toggled **ON**, immediately moves all live open & pinned tabs from `vertical-sidebar` to `preferredTopLayout` and reveals the **Top Bar Style (`Compact` / `Classic`)** segmented control.
   - When toggled **OFF**, immediately restores `vertical-sidebar` (`sidebarCollapsed = false`) with every open tab, scroll position, and audio state intact.
   - Secondary sections inside Settings: **New Tab Opens** (`Start Page` / `Command Bar`), **Appearance** (`System` / `Light` / `Dark`), **Start Page Clock** toggle, **Palette / Vibrancy / Corner Precision / Brand Icon**, **Default Search Engine**, and **Content Blocker**.

2. **Three Tab Architectures (`src/components/BrowserChrome.tsx`):**
   - **Auto-Slim Vertical Sidebar (`216pt`, Default):**
     - Top bar: macOS traffic lights + Back / Forward / Reload + Collapse Sidebar (`⌘B`).
     - Inline editable URL bar (`30pt` tall, lock/search icon, displays clean domain when unfocused, full URL selected on focus, `⌘K` trigger button on right).
     - Adaptive Pinned Tabs grid (`1-col` if 1 pinned, `2-col` if 2 pinned, `3-col` if 3+ pinned; drag-reorderable; right-click or hover unpin button).
     - Hairline divider → scrollable Open Tabs list (`32pt` row height, favicon, truncated title, live animated 3-bar audio equalizer/mute toggle, hover Pin & Close `×`, drag-and-drop reorder within pin group) → `+ New Tab` row.
     - Compact frosted **Sidebar Mini Music Player** card right above the footer.
     - Bottom bar: 15pt monochrome logo + active Space name on left; **Spaces** colored switcher dots + Settings gear icon on right.
     - When collapsed (`⌘B`): transforms cleanly into a slim `40pt` top bar (traffic lights, expand sidebar icon, 15pt mono logo, centered URL bar, `+`, Music button, Settings gear).
   - **Compact Top Bar (`42pt` single row):**
     - Traffic lights + 15pt mono logo + Back/Forward + inline `220–270pt` compact URL pill + horizontal scrollable tabs strip (pinned tabs render as compact `34pt` icon chips; unpinned up to `156pt` with audio bar & hover `×`) + `+` + Music icon + Settings gear.
   - **Classic Top Tabs (`74pt` two rows):**
     - Row 1 (`36pt`): Traffic lights + traditional horizontal tab strip + `+`.
     - Row 2 (`38pt`): 15pt mono logo + Back/Forward/Reload + centered `460pt` max-width Address Bar + Pin active tab + Music icon + Settings gear.

3. **Tab Engine & Edge-Case Rules (`src/lib/browserEngine.ts`):**
   - **Closing Active Tab:** Selects `remaining[min(closedIndex, remaining.count - 1)]`. Closing the **last** open tab automatically creates a clean Start Page tab (never leaves an empty broken window).
   - **Pinning:** Pinned tabs are always kept grouped before unpinned tabs while preserving relative order, and appear across all Spaces.
   - **Drag-and-Drop Reordering:** Reordering is permitted within the pinned group or within the unpinned group; dragging across the pin boundary is safely ignored (unless explicitly pinned/unpinned).
   - **Per-Tab History:** Full back/forward history stack (`WKWebView.backForwardList` for real web pages + Start Page entry at index 0).

4. **Start Page (`src/components/StartPageView.tsx`):**
   - Centered `600pt` container over frosted desktop vibrancy.
   - `52pt` active brand squircle icon + optional `36pt` Light `tabular-nums` clock + subtle greeting (`Good morning/afternoon/evening · <BrandName>`).
   - Instant-focus glass URL/search bar (`⌘K` chip when empty, accented arrow submit button when typing).
   - Single row of **6 minimalist pinned favorite tiles** (`grid-cols-6` desktop), hover subtle `-2pt` lift. Zero news feeds, ads, or clutter.

5. **Spotlight Command Bar (`src/components/CommandPalette.tsx`, `⌘K`):**
   - Centered `560pt` frosted glass dialog with `11%` top offset.
   - Fuzzy matches open tabs + SQLite FTS5 history/bookmarks + direct URL/search + quick browser commands.
   - **Deduplication Rule:** Never show a duplicate Favorite row if an Open Tab with the exact same URL already matches.
   - Keyboard: `↑` / `↓` wraparound selection, `Enter` executes, `Esc` dismisses.
   - Respects **New Tab Trigger Mode** (`Command Bar` mode opens the modal with `openInNewTab = true` when pressing `⌘T` or `+`).

6. **Integrated Frosted Music Player (`src/components/MusicPlayerPopover.tsx`, `⌘M`):**
   - **Sidebar Mini-Player:** Compact frosted card (`28pt` square art, title, artist, circular Play/Pause, `2pt` accented progress hairline). Clicking opens full popover.
   - **Full Frosted Popover (`380pt`):**
     - Header: `Now Playing` + live 3-bar equalizer when playing + close `×`.
     - Hero row: `84pt` square album art + bold title + `Artist · Album` + source label (`Ambient Focus` / `Local Audio` / `Tab Media`).
     - Interactive timeline scrubber + `tabular-nums` elapsed (`0:46`) & remaining (`-2:56`).
     - Transport row: Mute + volume slider on left; Previous, `40pt` circular accented Play/Pause (high-contrast foreground guaranteed across all 5 palettes!), Next in center; `⌘M` hint on right.
     - **Up Next Queue:** Clickable tracks with `26pt` square art, title, artist, and `tabular-nums` duration + "+ Add Local Music" action.
     - Ships the 4 offline ambient synth presets (*Glass Horizon* Dmaj9 `[146.83, 220.0, 277.18, 329.63] Hz`, *Alabaster Light* Gmaj7 `[196.0, 246.94, 293.66, 369.99] Hz`, *Optical Drift* Cmaj9 `[130.81, 196.0, 246.94, 293.66] Hz`, *Midnight Silk* Fm7 `[174.61, 207.65, 261.63, 311.13] Hz`) AND bridges live WebKit tab media!

---

## 3. Core Technical Integration Blueprints (Zero-Guessing Contracts)

These four engineering contracts eliminate the trickiest macOS SwiftUI + WebKit bugs before a single line is written.

### Contract A — Zero-Reload Side ↔ Top Switching (`WebViewRegistry` + `WebViewHostNSView`)
**The Trap:** In SwiftUI, toggling between `HStack { Sidebar; WebView }` and `VStack { TopBar; WebView }` changes the structural view identity of `WebView`, which normally destroys and recreates `NSViewRepresentable` (reloading the active webpage and killing audio!).

**The Mandatory Solution:**
1. Store every live `WKWebView` in a `@MainActor final class WebViewRegistry` dictionary (`private var views: [UUID: WKWebView] = [:]`).
2. `WebViewContainer: NSViewRepresentable` returns a lightweight container `NSView` (`WebViewHostView`). In `updateNSView(_ hostView: WebViewHostView, context:)`:
   - Look up `let targetWebView = registry.webView(for: activeTab)`.
   - If `hostView.subviews.first !== targetWebView`: remove `targetWebView` from any previous superview (without destroying it!), remove old subviews from `hostView`, add `targetWebView` with Auto Layout edges pinned to `hostView` (`translatesAutoresizingMaskIntoConstraints = false`).
3. Result: Flipping **"Move Tabs to Top"** in Settings (`⌘,`) reparents the exact live `WKWebView` in **< 2 ms** with **zero page reload, zero scroll jump, and zero audio stutter**.

### Contract B — GRDB.swift v7 SQLite WAL + FTS5 Schema (`Sources/Storage/BrowserDatabase.swift`)
Use `DatabasePool` (WAL mode) with these exact initial tables and FTS5 sync triggers:

```sql
CREATE TABLE spaces (
    id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    dotColorHexDark TEXT NOT NULL,
    dotColorHexLight TEXT NOT NULL,
    sortOrder INTEGER NOT NULL
);

CREATE TABLE saved_tabs (
    id TEXT PRIMARY KEY,
    spaceId TEXT NOT NULL REFERENCES spaces(id) ON DELETE CASCADE,
    title TEXT NOT NULL,
    url TEXT NOT NULL,
    isPinned INTEGER NOT NULL DEFAULT 0,
    sortOrder INTEGER NOT NULL,
    lastActiveAt REAL NOT NULL
);

CREATE TABLE history_entries (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    url TEXT NOT NULL UNIQUE,
    title TEXT NOT NULL,
    visitCount INTEGER NOT NULL DEFAULT 1,
    lastVisitedAt REAL NOT NULL
);

CREATE VIRTUAL TABLE history_fts USING fts5(
    title, url, content='history_entries', content_rowid='id', tokenize='unicode61'
);

CREATE TRIGGER history_ai AFTER INSERT ON history_entries BEGIN
    INSERT INTO history_fts(rowid, title, url) VALUES (new.id, new.title, new.url);
END;
CREATE TRIGGER history_au AFTER UPDATE ON history_entries BEGIN
    INSERT INTO history_fts(history_fts, rowid, title, url) VALUES('delete', old.id, old.title, old.url);
    INSERT INTO history_fts(rowid, title, url) VALUES (new.id, new.title, new.url);
END;
CREATE TRIGGER history_ad AFTER DELETE ON history_entries BEGIN
    INSERT INTO history_fts(history_fts, rowid, title, url) VALUES('delete', old.id, old.title, old.url);
END;

CREATE TABLE bookmarks (
    id TEXT PRIMARY KEY,
    title TEXT NOT NULL,
    url TEXT NOT NULL UNIQUE,
    isStartFavorite INTEGER NOT NULL DEFAULT 0,
    sortOrder INTEGER NOT NULL DEFAULT 0,
    createdAt REAL NOT NULL
);

CREATE TABLE downloads (
    id TEXT PRIMARY KEY,
    filename TEXT NOT NULL,
    sourceUrl TEXT NOT NULL,
    destinationPath TEXT NOT NULL,
    totalBytes INTEGER NOT NULL DEFAULT 0,
    receivedBytes INTEGER NOT NULL DEFAULT 0,
    state TEXT NOT NULL, -- 'inProgress' | 'completed' | 'failed' | 'cancelled'
    startedAt REAL NOT NULL
);
```

### Contract C — Leak-Free WebKit Media Bridge (`media-bridge.js` + `WeakScriptMessageHandler`)
1. **Leak Prevention:** Never register `self` directly in `userContentController.add(self, name: "mediaBridge")`. Always wrap in:
   ```swift
   final class WeakScriptMessageHandler: NSObject, WKScriptMessageHandler {
       weak var delegate: WKScriptMessageHandler?
       init(_ delegate: WKScriptMessageHandler) { self.delegate = delegate }
       func userContentController(_ controller: WKUserContentController, didReceive message: WKScriptMessage) {
           delegate?.userContentController(controller, didReceive: message)
       }
   }
   ```
   And explicitly call `webView.configuration.userContentController.removeScriptMessageHandler(forName: "mediaBridge")` inside `WebViewRegistry.destroy(tabId:)` when closing a tab.
2. **JS Message Schema (`Resources/Scripts/media-bridge.js`):**
   - Observes `play`, `pause`, `volumechange`, `timeupdate` (throttled to 1 Hz) on `<audio>` and `<video>` elements + `navigator.mediaSession.metadata`.
   - Posts JSON to `window.webkit.messageHandlers.mediaBridge.postMessage({ playing, muted, title, artist, album, artworkUrl, currentTime, duration })`.
   - Exposes `window.__sequoiaMedia = { togglePlay(), setMuted(bool), seek(seconds) }` so the tab's mute button and the frosted Music Player Popover control web media cleanly.

### Contract D — Full Keyboard Shortcut Matrix (Registered via AppKit/SwiftUI `Commands`)
Register all shortcuts at the menu/command level so webpage `<input>` focus never hijacks browser navigation:

| Shortcut | Action | Notes |
| :--- | :--- | :--- |
| `⌘T` | New Tab | Opens Start Page OR Spotlight Command Bar depending on `newTabMode` |
| `⌘W` | Close Active Tab | Selects nearest neighbor; last tab spawns clean Start Page |
| `⇧⌘T` | Reopen Last Closed Tab | Maintains bounded 25-entry closed-tab stack |
| `⇧⌘N` | New Private Tab | Uses `WKWebsiteDataStore.nonPersistent()` |
| `⌘K` | Toggle Command Bar | Fuzzy open tabs + FTS5 history/bookmarks + URL + actions |
| `⌘L` | Focus Address Bar | Selects full URL cleanly |
| `⌘B` | Toggle Sidebar Collapse | Collapses/expands 216pt Vertical Sidebar |
| `⌘,` | Toggle Settings Sheet | Houses the flagship **"Move Tabs to Top"** toggle |
| `⌘M` | Toggle Music Player | Opens/closes frosted Now Playing popover |
| `⌘R` / `⇧⌘R` | Reload / Hard Reload | `reload()` / `reloadFromOrigin()` |
| `⌘[` / `⌘]` | Back / Forward | Also supported via native 2-finger trackpad swipe |
| `⌘F` | Find in Page | Native `WKWebView.find(_:configuration:)` bar |
| `⌘+` / `⌘-` / `⌘0` | Page Zoom In / Out / Reset | Adjusts `WKWebView.pageZoom` cleanly |
| `⌘1`–`⌘9` | Switch to Tab 1–9 | `⌘9` jumps to last tab |
| `⌃Tab` / `⌃⇧Tab` | Next / Previous Tab | Cycles tabs within active Space |

---

## 4. Antigravity 6-Phase Execution Playbook

Execute strictly one phase at a time following the multi-agent ownership rules in `AGENT.md`. **Do not start Phase N+1 until Phase N compiles cleanly with Swift 6 strict concurrency, passes `xcodebuild test -project SequoiaBrowser.xcodeproj -scheme SequoiaBrowser -destination 'platform=macOS,arch=arm64'`, and satisfies its Exit Gate.**

### Phase 0 — Prototype Audit & Project Scaffolding
1. Inspect `AGENT.md`, `OPEN_SOURCE_STACK_AND_SETUP.md`, `src/lib/designSpec.ts`, `src/lib/browserEngine.ts`, and `src/components/*`.
2. Create `native/project.yml` (exact spec from `OPEN_SOURCE_STACK_AND_SETUP.md` §5), `native/Resources/SequoiaBrowser.entitlements`, `native/Resources/Info.plist`, and `native/.swiftlint.yml`.
3. Generate `native/Resources/AppIcon.icns` from the exported prototype SVG logo via `resvg` + `iconutil`.
4. **Exit Gate:** `cd native && xcodegen generate && xcodebuild test -project SequoiaBrowser.xcodeproj -scheme SequoiaBrowser -destination 'platform=macOS,arch=arm64' CODE_SIGN_IDENTITY="-" CODE_SIGNING_REQUIRED=NO` passes with 0 errors and 0 Swift 6 concurrency warnings.

### Phase 1 — Core Window, Stable `WKWebView` Registry & Tab Engine
1. Build `BrowserWindowController` (`.fullSizeContentView`, `titlebarAppearsTransparent = true`, `12pt` continuous corners, `NSVisualEffectView` backing).
2. Build `Models.swift`, `URLResolver.swift`, `TabStore.swift`, and `WebViewRegistry.swift` (implementing Contract A + `WKNavigationDelegate` + `WKUIDelegate` including OAuth-safe `createWebViewWith` preserving the passed `WKWebViewConfiguration`, native JS `alert`/`confirm`/`prompt`, and `runOpenPanelWith`).
3. Implement background tab hibernation: unpinned inactive tabs idle >15 min (and not playing audio) capture state & release their `WKWebView`; clicking restores seamlessly.
4. Port unit tests from `src/lib/browserEngine.test.ts` into `Tests/CoreTests/TabStoreTests.swift` and `URLResolverTests.swift`.
5. **Exit Gate:** Cold launch <400 ms; real websites (Apple Docs, GitHub, YouTube, `http://localhost`) render smoothly; `⌘T`, `⌘W`, `⇧⌘T`, `⌘L`, `⌘R`, Back/Forward, and trackpad swipe all work; `xcodebuild test` passes 100%.

### Phase 2 — Dual Layouts, Settings "Move Tabs to Top" Toggle, Start Page & `⌘K` Command Bar
1. Build `DesignTokens.swift` and `BrandMarkView.swift` (all 5 palettes, 3 vibrancy presets, 3 corner radii, 4 geometric brand marks, Light/Dark pairs).
2. Build `BrowserShellView`, `VerticalSidebarView`, `CompactTopBarView`, and `ClassicTopBarView` backed by `WebViewHostView` (Contract A).
3. Build `SettingsSheetView` (`⌘,`) featuring the prominent **"Move Tabs to Top"** toggle switch, Side/Top buttons, Compact/Classic selector, New Tab Trigger mode, Start Page Clock toggle, and full Appearance customization.
4. Build `StartPageView` (zero-clutter 600pt layout with 6 customizable favorite tiles) and `CommandPaletteView` (`⌘K` fuzzy switcher with deduplication + keyboard navigation).
5. **Exit Gate:** Start playing a YouTube video, open Settings (`⌘,`), flip **"Move Tabs to Top"** ON → switch Compact ↔ Classic → flip OFF back to Side Bar. Confirm **0 page reloads, 0 audio hiccups, 0 lost tabs**, and crisp contrast in both Light and Dark Mode.

### Phase 3 — GRDB v7 SQLite Persistence, Downloads, Find-in-Page & Private Tabs
1. Implement `BrowserDatabase.swift` with GRDB v7 `DatabasePool` WAL + FTS5 schema (Contract B) and unit tests (`BrowserDatabaseTests.swift`).
2. Wire live history recording (skipped for Private tabs!), bookmarks, customizable Start Page favorites, and full crash-safe Session Restore on launch.
3. Connect `CommandSearchEngine` to FTS5 history & bookmarks (<10 ms query latency).
4. Implement `WKDownloadDelegate` + frosted `DownloadsPopoverView`, Find-in-Page (`⌘F`), Page Zoom (`⌘+`/`⌘-`/`⌘0`), and Private Tabs (`⇧⌘N` using `.nonPersistent()`).
5. **Exit Gate:** Quit and relaunch app → tabs, pinned tabs, and Spaces restore accurately; `⌘K` returns instant FTS5 matches; downloads save cleanly to `~/Downloads`; Private tab leaves 0 rows in `history_entries`.

### Phase 4 — Native C++ Ad Blocker (`WKContentRuleList`) & Isolated Spaces
1. Build `scripts/build-blocklist.mjs` and commit validated `Resources/ContentBlockers/default-rules.json` (EasyList + EasyPrivacy + Peter Lowe's list, <140k WebKit-safe rules).
2. Implement `ContentBlockerService` compiling & caching rules asynchronously via `WKContentRuleListStore`, plus a one-click per-site shield toggle in the URL bar.
3. Wire `WKWebsiteDataStore(forIdentifier: space.id)` per Space (`Engineering`, `Design`, `Reading` + user-created Spaces) so logins/cookies stay isolated per Space.
4. Add optional free **Userscripts** support (`WKUserScript` injection per domain).
5. **Exit Gate:** Heavy ad-laden pages load measurably faster with ads blocked; signing into a site in Space A does not share session cookies in Space B.

### Phase 5 — Integrated Frosted-Glass Music Player (`⌘M`)
1. Implement `MusicPlayerService` combining:
   - Lock-free `AVAudioEngine` + `AVAudioSourceNode` ambient focus synth (exact 4 chord presets from `src/lib/musicPlayer.ts`, zero audio-thread allocations/locks)
   - Local audio file playback (`AVPlayer` + `NSOpenPanel` for `.mp3`/`.m4a`/`.flac`/`.wav` + `AVURLAsset` artwork/metadata)
   - WebKit `media-bridge.js` (`WKUserScript` + `WeakScriptMessageHandler`, Contract C) driving live tab equalizer bars, per-tab mute, and remote playback control of YouTube/SoundCloud/Bandcamp tabs
   - macOS `MPNowPlayingInfoCenter` + `MPRemoteCommandCenter` media keys.
2. Build `SidebarMiniPlayerView` and `MusicPlayerPopoverView` (`⌘M`) with palette-aware Play button contrast, `tabular-nums` timestamps, scrubber, volume slider, and Up Next queue.
3. Port unit tests from `src/lib/musicPlayer.test.ts` into `Tests/CoreTests/MusicPlayerTests.swift`.
4. **Exit Gate:** Ambient synth plays smoothly with zero clicks/pops; local MP3/FLAC plays with metadata; active YouTube tab appears in the player & responds to Play/Pause/Mute; MacBook media keys control playback cleanly.

### Phase 6 — Performance Profiling, Hardening & Release Packaging
1. Run `swiftformat .` and `swiftlint --strict` (must pass with 0 errors).
2. Profile Release `arm64` build in **Xcode Instruments**:
   - *App Launch:* verify cold start **< 400 ms**.
   - *Allocations & Leaks:* open and close **30 heavy tabs** → verify **0 leaked `WKWebView` / `WKScriptMessageHandler` instances** and idle RAM **< 120 MB**.
   - *Energy Log:* verify minimal idle CPU (<1%) on fanless M4 MacBook Air.
3. Build, ad-hoc sign (`codesign --force --deep --sign -`), verify `.app` size **< 20 MB**, and package `build/SequoiaBrowser-arm64.dmg` via `create-dmg`.

---

## 5. Final Acceptance Checklist (Definition of Done)

Antigravity must verify and check off **every single item** before declaring the browser complete:

- [ ] **100% Free & Open-Source Audit:** Zero paid packages, zero paid API keys, zero telemetry, builds with free local ad-hoc signing (`CODE_SIGN_IDENTITY = "-"`).
- [ ] **Performance Budgets Met:** Cold launch <400 ms, `.app` bundle <20 MB, idle RAM <120 MB, tab switch <16 ms, 0 memory leaks across 30 open/close tabs.
- [ ] **Prototype Visual Parity:** Exact macOS Sequoia frosted glass (`.ultraThinMaterial`), `12pt` continuous window corners, all 5 palettes, 3 vibrancy presets, 3 corner radii, 4 vector brand marks, crisp Light & Dark contrast.
- [ ] **Settings Side ↔ Top Toggle (`⌘,`):** Toggling **"Move Tabs to Top"** moves all open & pinned tabs seamlessly between Vertical Sidebar and Compact/Classic Top Bar with **zero page reload**.
- [ ] **Real Web Browsing Completeness:** HTTPS + `http://localhost` (ATS configured), OAuth popups (`createWebViewWith` preserving configuration), downloads manager, Find-in-Page (`⌘F`), Zoom, trackpad swipe gestures, fullscreen video, session restore, Private tabs (`⇧⌘N`).
- [ ] **Spotlight Command Bar (`⌘K`):** <10 ms fuzzy search across open tabs (deduplicated), SQLite FTS5 history/bookmarks, direct URL/search, and browser commands via keyboard.
- [ ] **Frosted Music Player (`⌘M`):** Sidebar mini-player + Top bar indicator + full frosted popover controlling ambient synth, local audio files, and live WebKit tab media + macOS media keys.
- [ ] **Native Ad Blocking & Spaces:** Compiled `WKContentRuleList` blocks ads/trackers in C++; each Space isolates cookies via `WKWebsiteDataStore`.
- [ ] **All Automated Tests Green:** `xcodebuild test` passes 100% of Core, Storage, Music, and Integration Leak tests; `swiftlint --strict` passes with 0 errors.
