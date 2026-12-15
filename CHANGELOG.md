# Changelog

All notable changes to this project are listed here. Versions follow
[Semantic Versioning](https://semver.org/), and the version lives in
`.claude-plugin/plugin.json`.

## 2026-12-14

### Added

- Added the
  [`design-critique-reviewer`](.claude/agents/client/design-critique-reviewer.md)
  agent to the kit's `client` layer: audits SwiftUI screens and the
  `Core/DesignSystem` foundation (token integrity, shared status contract,
  accessibility built in, tier-gated delight) with a `BLOCK/WARN/PASS`
  line-anchored report — a Facta-Dev customization of the ei2
  [`specialist-design`](https://facta.dev/products/ei2) methodology, used
  under its MIT license (see `CREDITS.md`).

### Changed

- Recorded the companion-series registry sweep: the README `Siblings` section
  and the `.claude/rules/playbooks.md` routing rule now read twenty-one
  implementations of the single playbook set, adding
  [`beautiful-devops-cli`](https://github.com/Facta-Dev/beautiful-devops-cli),
  [`beautiful-devops-extension`](https://github.com/Facta-Dev/beautiful-devops-extension)
  and [`beautiful-devops-mobile`](https://github.com/Facta-Dev/beautiful-devops-mobile);
  the same series-wide sweep normalized the eval-runner grader front matter to
  the `focus` enum the installed CLI accepts in the siblings that carry
  graders.
- Established the changelog convention: every change to this repository ships
  a dated entry here in the same change; README.md carries the synthesis and
  link.

## [Unreleased]

## [0.1.2] - 2026-12-14

Released with this date's content: see the details below.


- Added an Open Code Review (`ocr`) pre-pass to the `review` skill: `ocr delegate preview|rule` selects the reviewable files and seeds the rule set, and a native `ocr review --model <tier>` pass can fold its line-level findings into the verdict.
- Added [`beautiful-devops`](https://github.com/Facta-Dev/beautiful-devops) as the fifteenth implementation; the series now reads fifteen implementations in the README and routing rule. The kit count stays thirteen.

- Added [`beautiful-mcp`](https://github.com/Facta-Dev/beautiful-mcp) as the fourteenth implementation; the series now reads fourteen implementations in the README and routing rule. The kit count stays thirteen.

- Documented the pre-code design contract ([`PLAYBOOK_BLUEPRINT.md`](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_BLUEPRINT.md)) in the routing rule and README; corrected the series count to thirteen.

### Added

- **Three skills for native iOS.** `ios-best-practices` steers new code toward
  views as code with no visual builders, Swift 6 strict concurrency and
  main-actor isolation, Swift packages that enforce the Domain/Data/UI/App
  layers, UDF with `@Observable` ViewModels, NavigationStack and validated
  deep links, GRDB and the outbox, Keychain secrets, APNs and the older-iPhone
  performance budget. `ios-review` reviews a view, ViewModel, package
  boundary, concurrency change, GRDB path, deep link, APNs handler or diff and
  ranks architecture and main-actor contracts first. `ios-port` ports a React
  Native, web, UIKit/storyboard or legacy screen to SwiftUI-as-code.
- **A drop-in SwiftLint and swift-format config.** `lints/.swiftlint.yml`
  pins the force-unwrap, error-handling, length/complexity and naming rules
  with `--strict`; `lints/.swift-format` is the formatter.
- **A SwiftPM example and proof gates.** `examples/minimal/` is a Swift
  package with an `@Observable` model and Swift Testing tests;
  `scripts/check-build.sh` runs `swift test` when Swift is installed.
  `scripts/check-lints.sh` runs SwiftLint on the clean control and the
  violation harness, with a visible SKIP when the tool is absent.
- **A validator and a test suite.** `scripts/check-skill.py` checks
  frontmatter, links, eval cases and the plugin manifests; the offline
  `scripts/check-examples.py` balances every Swift block; `tests/` covers the
  validator, wording, lints config and gates.
- **A worked review.** `examples/review-inventory.md` shows the report shape
  and the architecture-first ranking on a small SwiftUI inventory screen.

[Unreleased]: https://github.com/Facta-Dev/beautiful-ios/compare/v0.1.2...HEAD
[0.1.2]: https://github.com/Facta-Dev/beautiful-ios/compare/v0.1.1...v0.1.2
