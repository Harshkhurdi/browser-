# Open-Source Tech Stack, Integration Architecture & Setup Guide

**Product:** Native macOS Sequoia Lightweight Web Browser (production build of the `Sequoia Browser Lab` prototype in this repository)  
**Chosen Architecture:** **Native macOS Swift 6 + SwiftUI + AppKit (`WKWebView`)**  
**Target Hardware & OS:** Apple Silicon Mac (`arm64` — designed for fanless Apple M4 MacBook Air, 16 GB RAM, macOS Sequoia 15.6+)  
**Budget & License Policy:** **$0 strictly.** 100% free & open-source software, built-in Apple macOS frameworks, free local signing, zero paid APIs, zero paid SDKs, zero Electron/Chromium bloat, zero telemetry.

---

## 1. Why Every Technology Here Was Chosen (and How They Fit Together)

Every piece of this stack was selected to maximize **launch speed (<400 ms)**, **battery life**, **low RAM on 16 GB**, and **zero friction under Swift 6 strict concurrency**:

```text
┌────────────────────────────────────────────────────────────────────────────┐
│                         macOS Sequoia App (.app < 20 MB)                   │
├────────────────────────────────────────────────────────────────────────────┤
│  UI & Window Layer (@MainActor)                                            │
│  ├─ AppKit NSWindow (.fullSizeContentView, transparent titlebar, menus)    │
│  ├─ SwiftUI Views (@Observable, .ultraThinMaterial / .thinMaterial)        │
│  └─ WebViewHostNSView (NSViewRepresentable -> stable WKWebView reparent)   │
├────────────────────────────────────────────────────────────────────────────┤
│  Core Engine (@MainActor, Pure Value Logic)                                │
│  ├─ TabStore (tabs, pin groups, Spaces, Side<->Top toggle, hibernation)    │
│  ├─ WebViewRegistry ([UUID: WKWebView] stable pool; never recreated)       │
│  └─ CommandSearchEngine (in-memory fuzzy tabs + async FTS5 history)        │
├─────────────────────────────┬──────────────────────────┬───────────────────┤
│  Web Engine (Out-of-Process)│  Persistence (Background)│  Audio (RT Thread)│
│  Apple WebKit (WKWebView)   │  GRDB.swift v7 (SQLite)  │  AVFoundation     │
│  • WKWebsiteDataStore/Space │  • WAL Mode (non-blocking)│  • AVAudioEngine │
│  • WKContentRuleList (C++)  │  • FTS5 Full-Text Index  │  • AVPlayer (local)│
│  • WKUserScript (Media/JS)  │  • Session Restore       │  • MediaPlayer    │
│  • WKDownloadDelegate       │  • History & Bookmarks   │    (Media Keys)   │
└─────────────────────────────┴──────────────────────────┴───────────────────┘
```

### Threading & Swift 6 Concurrency Contract (Zero Deadlocks, Zero Warnings)
To ensure every technology works cleanly together under **`SWIFT_STRICT_CONCURRENCY = complete`**:
1. **`@MainActor` (UI + WebKit Domain):** `TabStore`, `WebViewRegistry`, `BrowserWindowController`, all SwiftUI Views, `WKNavigationDelegate`, `WKUIDelegate`, `WKDownloadDelegate`, and `MPNowPlayingInfoCenter`. WebKit and AppKit require main-thread access; isolating them to `@MainActor` eliminates race conditions completely.
2. **GRDB `DatabasePool` (Background SQLite I/O):** All database writes (`history`, `bookmarks`, `session_tabs`) run asynchronously via `await dbPool.write { ... }` on GRDB's background writer queue. Reads (`⌘K` FTS5 search) run concurrently on WAL reader connections—**never blocking a 60Hz/120Hz UI frame**. All GRDB record models MUST conform to `Sendable`, `Codable`, `FetchableRecord`, and `PersistableRecord`.
3. **WebKit Background Rule Compilation:** `WKContentRuleListStore` compiles EasyList/EasyPrivacy JSON off the critical startup path inside an unstructured `Task`, caching the compiled bytecode on disk so subsequent launches load it in <15 ms.
4. **AVFoundation Real-Time Audio Thread:** `AVAudioSourceNode`'s render callback runs on a real-time CoreAudio thread. **Never** acquire Swift locks, touch `@MainActor`, or allocate memory inside the audio render callback—pass frequency/volume/mute parameters via lock-free atomic values or an `os_unfair_lock`-free snapshot buffer.

---

## 2. System & CLI Prerequisites (100% Free)

Install these free tools on macOS Sequoia 15.6+ before running Antigravity:

| Tool | Exact Role | Version / Target | License / Cost | Install Command |
| :--- | :--- | :--- | :--- | :--- |
| **Xcode** | Swift 6 compiler, macOS 15+ SDK, `actool`, Instruments profiler | Xcode 16.2+ / 26.3 | Free (Mac App Store) | Install from Mac App Store, then `sudo xcode-select --switch /Applications/Xcode.app/Contents/Developer` |
| **Xcode CLT** | `swift`, `codesign`, `iconutil`, `clang` | Matching Xcode | Free | `xcode-select --install` |
| **Homebrew** | macOS open-source package manager | Latest | BSD-2-Clause | `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` |
| **XcodeGen** | Generates `.xcodeproj` cleanly from `project.yml` (prevents Xcode merge conflicts) | `2.42+` | MIT | `brew install xcodegen` |
| **SwiftFormat** | Deterministic Swift code formatting | Latest | MIT | `brew install swiftformat` |
| **SwiftLint** | Static analysis & bug-prevention rules | Latest | MIT | `brew install swiftlint` |
| **resvg** | Renders exported `.svg` brand logos to razor-sharp PNGs for `.icns` | Latest | MPL-2.0 | `brew install resvg` |
| **create-dmg** | Builds clean Apple Silicon `.dmg` installers | Latest | MIT | `brew install create-dmg` |
| **hyperfine** | Measures cold launch latency & CLI script speed | Latest | MIT / Apache-2.0 | `brew install hyperfine` |
| **Node.js** *(build-time only)* | Runs the optional free ad-block rule converter script (`scripts/build-blocklist.mjs`) | v20+ LTS | MIT | `brew install node` (already installed if running this prototype) |
| **Git & `gh`** | Source control & free GitHub Releases hosting | Latest | GPL-2.0 / MIT | `brew install git gh` |

### One-Shot Machine Verification Script
Run this on the M4 MacBook Air to verify readiness:
```bash
set -euo pipefail
uname -m                       # Must print: arm64
sw_vers -productVersion        # Must be >= 15.0 (Sequoia 15.6+)
swift --version                # Must be Swift 6.0+
xcodebuild -version
brew install xcodegen swiftformat swiftlint resvg create-dmg hyperfine gh
```

---

## 3. Built-In Apple macOS Frameworks (0 MB Binary Overhead, Free)

Rely on Apple's native frameworks for every OS-level capability so the app stays under **20 MB** and compiles in **2–5 seconds**:

| Framework | Exact Responsibility | Core APIs Used |
| :--- | :--- | :--- |
| **SwiftUI** | Sidebar, Compact/Classic Top Bars, Start Page, Settings (`⌘,`), Command Bar (`⌘K`), Music Player (`⌘M`), Downloads Popover | `@Observable`, `.ultraThinMaterial`, `.thinMaterial`, `.regularMaterial`, `Commands`, `.keyboardShortcut`, `Shape`, `NSViewRepresentable` |
| **AppKit** | Transparent full-size window, native vibrancy, menu bar, drag-and-drop polish, open/save panels, keyboard event safety | `NSWindow`, `NSWindowController`, `NSVisualEffectView`, `NSApplicationDelegate`, `NSOpenPanel`, `NSSavePanel`, `NSPasteboard`, `NSWorkspace` |
| **WebKit** | Web rendering, isolated Space cookies, C++ ad blocking, userscripts, media bridge, downloads, find-in-page, zoom | `WKWebView`, `WKWebViewConfiguration`, `WKNavigationDelegate`, `WKUIDelegate`, `WKDownloadDelegate`, `WKWebsiteDataStore(forIdentifier:)`, `WKContentRuleListStore`, `WKUserContentController`, `WKUserScript`, `WKFindConfiguration` |
| **AVFoundation** | Built-in zero-weight ambient focus synth + local audio file playback (MP3, FLAC, M4A, WAV) | `AVAudioEngine`, `AVAudioSourceNode`, `AVAudioUnitEQ`, `AVPlayer`, `AVPlayerItem` |
| **MediaPlayer** | Syncs browser Music Player with macOS Control Center & MacBook hardware media keys (`F7`/`F8`/`F9`) | `MPNowPlayingInfoCenter`, `MPRemoteCommandCenter` |
| **Security** | Local encrypted credential/secret storage | macOS Keychain (`SecItemAdd`, `SecItemCopyMatching`, `SecItemDelete`) |
| **OSLog** | Fast, zero-overhead structured local logging (no external telemetry) | `Logger(subsystem:category:)` |
| **UniformTypeIdentifiers** | Download MIME/file type handling & audio file picker filters | `UTType.audio`, `UTType.mp3`, `UTType.mpeg4Audio`, `UTType.flac` |
| **Swift Testing** | Native Swift 6 fast unit tests (`@Test`, `#expect`) | `Testing` module |

---

## 4. Open-Source Swift Packages (Strict Minimal Dependency Budget)

Keep third-party Swift dependencies tightly curated so compile times stay instantaneous and transitive bloat stays near zero.

### Required Core Dependency (1 Package)

1. **`GRDB.swift` (v7.0.0+)** — `https://github.com/groue/GRDB.swift`
   - **License:** MIT (100% Free)
   - **Why v7 Specifically:** GRDB v7 has native Swift 6 strict concurrency (`Sendable`) support, `DatabasePool` WAL-mode concurrency, and built-in **SQLite FTS5** full-text indexing. *(Do NOT pin GRDB v6—it emits Swift 6 concurrency warnings.)*
   - **Used For:**
     - Sub-5ms `⌘K` Command Bar full-text prefix search across History & Bookmarks
     - Crash-safe Session Restore (`spaces`, `saved_tabs`, pinned order, active tab)
     - Customizable Start Page favorite tiles & Download records

### Optional Open-Source Packages (Add Only in Later Phases If Needed)

2. **`SwiftSoup` (v2.7.0+)** — `https://github.com/scinfu/SwiftSoup` *(Optional — Reader Mode)*
   - **License:** MIT (100% Free)
   - **Use:** Clean HTML article parsing if implementing a 1-click distraction-free Reader View (like the prototype's *Minimal Essay Reader*).
3. **`Sparkle` (v2.6.0+)** — `https://github.com/sparkle-project/Sparkle` *(Optional — Public Releases)*
   - **License:** MIT (100% Free)
   - **Use:** Free open-source macOS auto-updater hosting `appcast.xml` on GitHub Releases. *(Skip in Phases 1–5; add only when shipping public builds.)*

### Explicitly Banned Dependencies
- **NO** Electron, Chromium, CEF, Gecko, or Qt binaries
- **NO** Alamofire or heavy networking wrappers (use built-in `URLSession` + `async/await`)
- **NO** Firebase, Sentry, TelemetryDeck, PostHog, Mixpanel, or any analytics/tracking SDK
- **NO** paid Apple Music / Spotify SDKs or paid search API keys

---

## 5. Ready-to-Use XcodeGen `project.yml`, `Info.plist` & Entitlements

Misconfigured macOS entitlements and App Transport Security (ATS) are the #1 cause of silent failures in native macOS browsers (e.g., `http://localhost:3000` failing to load, downloads failing to write, or `codesign` failing without a paid Apple team). Use this exact verified configuration:

### A. `project.yml` (XcodeGen Blueprint)
```yaml
name: SequoiaBrowser
options:
  bundleIdPrefix: io.sequoiabrowser
  deploymentTarget:
    macOS: "15.0"
  xcodeVersion: "16.2"
  generateEmptyDirectories: true

packages:
  GRDB:
    url: https://github.com/groue/GRDB.swift
    from: "7.0.0"

settings:
  base:
    SWIFT_VERSION: "6.0"
    SWIFT_STRICT_CONCURRENCY: complete
    ARCHS: arm64
    ONLY_ACTIVE_ARCH: YES
    ENABLE_HARDENED_RUNTIME: NO
    CODE_SIGN_STYLE: Manual
    CODE_SIGN_IDENTITY: "-"
    DEVELOPMENT_TEAM: ""

targets:
  SequoiaBrowser:
    type: application
    platform: macOS
    sources:
      - path: Sources
      - path: Resources
        buildPhase: resources
    dependencies:
      - package: GRDB
        product: GRDB
    info:
      path: Resources/Info.plist
      properties:
        CFBundleDisplayName: Sequoia Browser
        CFBundleExecutable: $(EXECUTABLE_NAME)
        CFBundleIdentifier: io.sequoiabrowser.app
        CFBundleName: Sequoia Browser
        CFBundlePackageType: APPL
        CFBundleShortVersionString: "0.1.0"
        CFBundleVersion: "1"
        LSMinimumSystemVersion: "15.0"
        LSApplicationCategoryType: public.app-category.productivity
        NSHighResolutionCapable: true
        NSPrincipalClass: NSApplication
        # MANDATORY for a web browser so http://localhost and legacy HTTP sites load
        NSAppTransportSecurity:
          NSAllowsArbitraryLoads: true
        # Enables setting as default macOS browser in System Settings
        CFBundleURLTypes:
          - CFBundleURLName: Web Site URL
            CFBundleURLSchemes:
              - http
              - https
    entitlements:
      path: Resources/SequoiaBrowser.entitlements
      properties:
        # Non-sandboxed for $0 local/open-source builds (allows unrestricted Downloads,
        # local music folder playback, and localhost dev tools without App Store entitlements)
        com.apple.security.app-sandbox: false

  SequoiaBrowserTests:
    type: bundle.unit-test
    platform: macOS
    sources:
      - path: Tests
    settings:
      base:
        GENERATE_INFOPLIST_FILE: YES
        SWIFT_VERSION: "6.0"
        SWIFT_STRICT_CONCURRENCY: complete
    dependencies:
      - target: SequoiaBrowser
```

> **Standard Test Command (Run inside `native/`):**
> ```bash
> xcodegen generate && xcodebuild test \
>   -project SequoiaBrowser.xcodeproj \
>   -scheme SequoiaBrowser \
>   -destination 'platform=macOS,arch=arm64' \
>   CODE_SIGN_IDENTITY="-" \
>   CODE_SIGNING_REQUIRED=NO
> ```

> **Why `com.apple.security.app-sandbox: false` + `CODE_SIGN_IDENTITY: "-"`?**
> Because this is a $0 open-source browser distributed locally / via GitHub Releases (not the $99/yr Mac App Store). Non-sandboxed ad-hoc signing lets users load `http://localhost`, save files cleanly to `~/Downloads`, pick local music folders for the Music Player, and compile cleanly with zero Apple Developer account errors.

---

## 6. Free Open-Source Ad & Tracker Blocker Pipeline

Apple's `WKContentRuleListStore` runs natively in C++ inside WebKit's network process, blocking ad/tracker requests **before they even allocate network buffers or DOM nodes**.

### Critical WebKit Rule Engine Constraints (Must Respect!)
1. **150,000 rules maximum per content rule list** (keep our default list around **40,000–80,000 high-impact rules** so first compilation finishes in <300 ms and memory stays tiny).
2. **ASCII-only URL filter regexes** (non-ASCII characters or unsupported PCRE lookbehinds cause `WKContentRuleListStore.compileContentRuleList` to throw an error and abort the entire list!).

### Reproducible Free Build-Time Rule Compiler (`scripts/build-blocklist.mjs`)
Run this free Node script (using open-source `@adguard/safari-converter-lib`, MIT/GPL) during repo setup or CI to produce a 100% WebKit-validated `Resources/ContentBlockers/default-rules.json`:

- **Input Free Open-Source Filter Lists:**
  1. EasyList: `https://easylist.to/easylist/easylist.txt`
  2. EasyPrivacy: `https://easylist.to/easylist/easyprivacy.txt`
  3. Peter Lowe's Ad & Tracking List: `https://pgl.yoyo.org/adservers/serverlist.php?hostformat=adblockplus`
- **Conversion Tool:** `@adguard/safari-converter-lib` (converts ABP/uBlock syntax cleanly into Apple's exact `[{ trigger: { "url-filter": ... }, action: { type: "block" | "css-display-none" } }]` schema, automatically stripping unsupported regexes and capping rule count safely).
- **Offline Fallback Guarantee:** Always commit a compact, validated starter `Resources/ContentBlockers/default-rules.json` (~2,000–50,000 verified rules) into git so Antigravity and offline contributors can compile and test ad-blocking immediately with zero internet dependency.

---

## 7. Free Search Engines & Privacy Defaults (Zero Paid APIs)

Configure standard free URL templates in Settings—no API keys needed:

| Engine | Search URL Template | Default |
| :--- | :--- | :---: |
| **DuckDuckGo** | `https://duckduckgo.com/?q=%@` | Default |
| **Startpage** | `https://www.startpage.com/do/dsearch?query=%@` | Optional |
| **Brave Search** | `https://search.brave.com/search?q=%@` | Optional |
| **Ecosia** | `https://www.ecosia.org/search?q=%@` | Optional |
| **Google** | `https://www.google.com/search?q=%@` | Optional |
| **Custom (e.g. SearXNG)** | User-entered URL with `{query}` placeholder | Optional |

---

## 8. Free Open-Source Music Player Audio Architecture

Mirrors the prototype's integrated frosted-glass Music Player (`src/components/MusicPlayerPopover.tsx`, `src/lib/musicPlayer.ts`, `src/lib/audioSynth.ts`) with **zero paid streaming APIs**:

1. **Built-In Procedural Ambient Focus Synth (`AVAudioEngine` + `AVAudioSourceNode`):**
   - Generates warm, low-pass filtered polyphonic chords in real time (0 KB of audio files bundled, instant offline playback).
   - Uses the exact 4 focus presets from the prototype (`Glass Horizon` Dmaj9, `Alabaster Light` Gmaj7, `Optical Drift` Cmaj9, `Midnight Silk` Fm7).
2. **Local Audio Library (`AVPlayer`):**
   - Users can add local `.mp3`, `.m4a`, `.flac`, or `.wav` files via native `NSOpenPanel` (`UTType.audio`) right into the Up Next queue.
   - Reads embedded ID3/MP4 title, artist, album, and artwork metadata using built-in `AVURLAsset.load(.commonMetadata)`.
3. **Active WebKit Tab Media Bridge (`Resources/Scripts/media-bridge.js`):**
   - Injected via `WKUserScript` into tabs; observes `<audio>`/`<video>` playback and `navigator.mediaSession.metadata` (YouTube, SoundCloud, Bandcamp, web radio) so the browser's frosted Music Player and Sidebar Mini-Player can display & control live web music seamlessly.
4. **macOS System Media Integration (`MediaPlayer`):**
   - Updates `MPNowPlayingInfoCenter.default().nowPlayingInfo` and handles `MPRemoteCommandCenter` (`playCommand`, `pauseCommand`, `togglePlayPauseCommand`, `nextTrackCommand`, `previousTrackCommand`, `changePlaybackPositionCommand`).

---

## 9. Free Branding, Icons & Packaging Pipeline

### A. Convert Prototype SVG Logo → Native macOS `.icns` & Asset Catalog
Export your favorite logo from the prototype's **Design Lab → Export Design Spec** (which downloads `<logo-id>-icon.svg` and `design-spec.json`), then run:

```bash
#!/usr/bin/env bash
set -euo pipefail
SVG_FILE="${1:-prism-slash-icon.svg}"
ICONSET="build/AppIcon.iconset"
rm -rf "$ICONSET" && mkdir -p "$ICONSET"

for size in 16 32 128 256 512; do
  resvg -w "$size" -h "$size" "$SVG_FILE" "$ICONSET/icon_${size}x${size}.png"
  double=$((size * 2))
  resvg -w "$double" -h "$double" "$SVG_FILE" "$ICONSET/icon_${size}x${size}@2x.png"
done

iconutil -c icns "$ICONSET" -o Resources/AppIcon.icns
echo "Generated Resources/AppIcon.icns"
```

### B. Build, Ad-Hoc Sign & Package Free Apple Silicon `.dmg` (`native/scripts/package-dmg.sh`)
```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")/.."
xcodegen generate

xcodebuild \
  -project SequoiaBrowser.xcodeproj \
  -scheme SequoiaBrowser \
  -configuration Release \
  -derivedDataPath build/DerivedData \
  ARCHS=arm64 \
  CODE_SIGN_IDENTITY="-" \
  CODE_SIGNING_REQUIRED=NO \
  build

APP_PATH="build/DerivedData/Build/Products/Release/Sequoia Browser.app"
codesign --force --deep --sign - "$APP_PATH"
du -sh "$APP_PATH"   # Verify < 20 MB

rm -f build/SequoiaBrowser-arm64.dmg
create-dmg \
  --volname "Sequoia Browser" \
  --window-pos 200 120 \
  --window-size 600 400 \
  --icon-size 100 \
  --icon "Sequoia Browser.app" 175 180 \
  --app-drop-link 425 180 \
  build/SequoiaBrowser-arm64.dmg \
  "$APP_PATH"
```

---

## 10. Complete Prototype-to-Native Mapping Index

Use this table as the cross-reference between the interactive React prototype in this repo and the native Swift 6 project Antigravity will build:

| Prototype Source File | What Antigravity Must Extract From It | Native Swift Target Module |
| :--- | :--- | :--- |
| `src/types/browser.ts` | Exact domain models (`DesignConfig`, `BrowserTab`, `HistoryEntry`, `FavoriteTile`, `SpaceDefinition`, `CommandItem`) | `Sources/Core/Models.swift` |
| `src/lib/designSpec.ts` | All 5 palettes (Light/Dark hexes + tints + squircle gradients), 3 vibrancy presets, 3 corner radii, 4 logo metadata specs, JSON export schema | `Sources/DesignSystem/DesignTokens.swift` |
| `src/lib/browserEngine.ts` | URL vs search parsing, tab close neighbor selection + last-tab Start Page rule, pin-group ordering & drag-reorder guard, history back/forward, fuzzy command scorer + open-tab deduplication | `Sources/Core/TabStore.swift`, `Sources/Core/URLResolver.swift`, `Sources/Core/CommandSearchEngine.swift` |
| `src/lib/browserEngine.test.ts` & `designSpec.test.ts` | Behavioral unit test cases to port directly into Swift Testing | `Tests/CoreTests/TabStoreTests.swift`, `URLResolverTests.swift`, `DesignTokensTests.swift` |
| `src/components/BrandLogo.tsx` | Exact `100×100` SVG paths for `Prism Slash`, `Kinetic Arc`, `Velo Monolith`, `Pure Aperture` in `squircle`, `mark`, and `mono` variants | `Sources/DesignSystem/BrandMarkView.swift` + `AppIcon.icns` |
| `src/components/BrowserChrome.tsx` | All 3 layouts: `VerticalSidebarChrome` (216pt, collapsible `⌘B`, adaptive 1/2/3-col pinned grid, tabs, mini-player, Spaces + Settings), `CompactTopChrome` (42pt), `ClassicTopChrome` (36pt + 38pt) | `Sources/Chrome/VerticalSidebarView.swift`, `CompactTopBarView.swift`, `ClassicTopBarView.swift` |
| `src/components/BrowserSettingsModal.tsx` | 440pt frosted Settings sheet with flagship **"Move Tabs to Top"** switch, Side/Top selector, Compact/Classic picker, New Tab Opens, Appearance | `Sources/Views/SettingsSheetView.swift` |
| `src/components/StartPageView.tsx` | Zero-clutter 600pt centered layout: 52pt squircle logo, optional 36pt light tabular clock, glass URL input with `⌘K` chip, single row of 6 minimalist favorite tiles | `Sources/Views/StartPageView.swift` |
| `src/components/CommandPalette.tsx` | 560pt centered Spotlight/Raycast modal: fuzzy tab switching, direct URL/search, keyboard `↑↓`/`Enter`/`Esc`, quick commands | `Sources/Views/CommandPaletteView.swift` |
| `src/components/MusicPlayerPopover.tsx` + `src/lib/musicPlayer.ts` + `src/lib/audioSynth.ts` | Sidebar mini-player + 380pt frosted popover (`⌘M`), 84pt square album art, scrubber, volume/mute, 4-track ambient synth & queue, palette-aware Play button contrast | `Sources/Music/MusicPlayerService.swift`, `MusicPlayerPopoverView.swift`, `SidebarMiniPlayerView.swift` |
| `src/components/DesignLabPanel.tsx` | Optional Appearance & Customization settings (Logo picker, Palette swatches, Vibrancy material, Corner precision, `design-spec.json` export) | `Sources/Views/SettingsSheetView.swift` (Appearance tab) |
| `src/index.css` | SF Pro + SF Mono stacks, 135ms `cubic-bezier(0.16, 1, 0.3, 1)` motion curve, 3-bar audio equalizer animation, `prefers-reduced-motion` compliance | `Sources/DesignSystem/MotionAndTypography.swift` |
