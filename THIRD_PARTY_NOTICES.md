# Dependency and rights inventory

This document distinguishes planned tools, research candidates and actual imports. The first milestone is personal use on one Mac. The GitHub repository is public. Check rights before committing third-party material, even during local development.

## Planned tools and system components

| Component | Role and terms |
| --- | --- |
| [Swift](https://www.swift.org/about/) | Open-source language and compiler |
| [Xcode and the Apple SDKs](https://www.apple.com/legal/sla/docs/xcode.pdf) | Apple-licensed tools and system frameworks. Use local signing. No paid membership for this workflow |
| [WebKit](https://webkit.org/licensing-webkit/) | System WKWebView, WebKit includes LGPL and BSD components. Do not bundle a separate engine |
| [SQLite](https://www.sqlite.org/copyright.html) | Public-domain system SQLite with FTS5 |
| [GRDB.swift](https://github.com/groue/GRDB.swift/tree/v7.12.1) | Planned Phase 3 dependency, MIT. Retain its upstream copyright and permission notice with the dependency |
| [XcodeGen](https://github.com/yonaskolb/XcodeGen) | MIT, build tool only |
| [SwiftLint](https://github.com/realm/SwiftLint), [SwiftFormat](https://github.com/nicklockwood/SwiftFormat) | Optional MIT development tools |
| [resvg](https://github.com/linebender/resvg) | Optional MPL-2.0 icon rendering tool |

Keep a record of source URL, pinned version, license, copyright, required notices, usage and local modifications for each new dependency or asset. Do not bundle the React demo, node_modules, secrets, third-party fonts, screenshots or demo content in the executable. Verify brand, wallpaper and album artwork rights separately. Use system fonts through system APIs.

## Project shortlist

Use this list to start the [reuse evaluation](AGENTS.md#reuse-before-implementation). These are evaluation candidates. Listing a project here does not add it to the app. The version links identify examples for inspection. Recheck maintenance, unresolved issues, security advisories, the exact source license and target compatibility when adopting or upgrading. A newer release or a better-supported alternative can win on current evidence.

| Phase | Upstream candidate | What to evaluate |
| --- | --- | --- |
| 0 | [XcodeGen](https://github.com/yonaskolb/XcodeGen) · MIT | Generate the project, shared scheme and test target from the existing template. Record the installed version. |
| 1 | [Swift Collections](https://github.com/apple/swift-collections/tree/1.7.8) · Apache 2.0 with Swift runtime exception | OrderedCollections for stable tab order when standard types become unwieldy. Inspect the [Swift 6.2 manifest](https://github.com/apple/swift-collections/blob/1.7.8/Package@swift-6.2.swift) and confirm actual resolution under Xcode 26.3. |
| 2 | [Fuse](https://github.com/krisk/fuse-swift) | Test local fuzzy matching, Unicode, ranking and latency. The [legacy 1.4.0 license](https://github.com/krisk/fuse-swift/blob/1.4.0/LICENSE) is MIT. The rewritten main line lists Apache 2.0. Check the exact stable tag, API and maintenance before selection. |
| 2 and 6 | [SnapshotTesting](https://github.com/pointfreeco/swift-snapshot-testing/tree/1.19.7) · MIT | Test-only comparison of deterministic chrome in light and dark mode. Inspect build cost and keep testing libraries out of the app. |
| 3 | [GRDB.swift](https://github.com/groue/GRDB.swift/tree/v7.12.1) · MIT | Use the existing migration, transaction and full-text search facilities. Test on the system SQLite build. |
| 4 | [AdGuard SafariConverterLib](https://github.com/AdguardTeam/SafariConverterLib/tree/v4.3.4) · GPLv3 and [EasyList / EasyPrivacy terms](https://easylist.to/pages/licence.html) | Evaluate the official offline converter and properly licensed lists for WKContentRuleList. Inspect converter, source lists, exceptions and generated data separately. Keep build tools outside the app. |
| 5 | [AudioKit](https://github.com/AudioKit/AudioKit/tree/5.7.2) · MIT | Evaluate only the audio processing the built-in frameworks do not already cover. Check each additional DSP module's license, CPU and real-time behavior. |
| 6 | [SwiftLint](https://github.com/realm/SwiftLint) and [SwiftFormat](https://github.com/nicklockwood/SwiftFormat) · MIT | Optional native checks. Reuse mature tools for analysis and formatting without changing the prototype. |

### Browser implementations worth studying

- [Zigzag](https://github.com/ZigaoWang/zigzag) includes [tab algorithms](https://github.com/ZigaoWang/zigzag/blob/main/Zigzag/Tabs/TabTree.swift), sleep policy and command search. Its full build specifies Xcode 27. Evaluate individual compatible modules and tests under their exact licenses. Retain applicable Apache 2.0 attribution and NOTICE material. Exclude its name, logo and app icon.
- [Crest](https://github.com/crest-browser/Crest) is useful for Spaces and session behavior. Its WebKit configuration also embeds a .NET core. Inspect MPL 2.0 obligations before any file reuse. Avoid adding another runtime or Chromium for these features.
- [DuckDuckGo Apple Browsers](https://github.com/duckduckgo/apple-browsers) provides examples of WebKit integration, permissions and privacy tests. Review individual Apache 2.0 sources. Exclude the private Duck Sans dependency, proprietary assets, production services and team signing configuration.

## Adoption records

No native third-party package is recorded as integrated at the planning stage. The lead adds one record here for each adopted package, copied module, test fixture or data set in the same change as adoption. Keep the installed inventory distinct from this shortlist.

| Field | Required evidence |
| --- | --- |
| Identity | Phase, purpose, upstream URL, exact tag and resolved commit, affected paths and owner |
| Scope | Runtime, build, test or data only, plus transitive packages and any build plugins |
| Rights | License and copyright at that revision, attribution, NOTICE and license file locations, modifications, source or share-alike requirements if applicable |
| Verification | Alternatives considered, reason chosen, no-cost local path, Mac test results, package footprint and any network access |
| Maintenance | Update source, review date, upstream changes, regression test and rollback steps |

For blocking data, record the input revision, checksum, conversion command, converter revision, output checksum and license assessment. EasyList's general terms allow a choice of GPL or Creative Commons Attribution-ShareAlike subject to exceptions. Check each list and external inclusion individually. If rights or usage are unclear, keep the data out of the public repository and use the reviewed fallback. Never assume that a public repository or a high star count grants permission.

The repository's owner has not selected a license for their own work. This inventory grants no additional rights. Before public distribution, obtain the owner's selection, review upstream and artwork terms and include actual required license texts. [GitHub licensing guidance](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository).
