# Dependency and rights inventory

This document tracks the plan. Verify the exact versions, license text and actual bundled files before any redistribution. There is no public release in the personal milestone.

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

Start with original WebKit rules. [AdGuard SafariConverterLib](https://github.com/AdguardTeam/SafariConverterLib) documents a GPLv3 Swift tool. [EasyList and EasyPrivacy](https://easylist.to/pages/licence.html) have licensing and attribution requirements. No external converter or third-party filter data is required. Before any future import, verify the precise input license, including any Peter Lowe data, transformation rights, required notices, reproducibility and target-WebKit compilation. Keep the converter and its output separately inventoried.

The repository's owner has not selected a license for their own work. This inventory grants no additional rights. Before public distribution, obtain the owner's selection, review upstream and artwork terms and include actual required license texts. [GitHub licensing guidance](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository).
