# Changelog

What's new in the Delphi plugin for Claude. Newest first. To get the latest version, see [Getting updates](README.md#getting-updates).

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [0.1.15] - 2026-12-17

### Changed
- Install says what to do if you added Delphi as a connector before: remove it once the plugin is installed, so Claude doesn't have every Delphi tool twice.

## [0.1.14] - 2026-12-17

### Added
- Ask how the Macro Regime or any of its scores has moved over time. (Pro)
- Ask about Delphi's Markets charts, with the data behind them. (Pro)
- Ask about Delphi's Allocation Index, Delphi's model allocation across asset classes. Claude presents it as Delphi's model, not a recommendation for you, and shows Delphi's statement on hypothetical results whenever it reports performance. (Pro)

### Changed
- Links to Reports, Notes, episodes and Delphi Markets pages come straight from Delphi, so they always open the right page.
- Claude reads Delphi's guide to the Markets scores before explaining them.

## [0.1.13] - 2026-12-16

### Changed
- The README shows the Macro Regime widget in small, medium and large. (Pro)

## [0.1.12] - 2026-12-16

### Fixed
- Plans are corrected: in Claude, the Macro Regime, the Macro Regime widget and the regime-change alert are part of Delphi Pro. Since 0.1.2 these were wrongly described as free; a free account can't get them through Claude. (Pro)
- Free accounts asking for the Macro Regime widget are told it's part of Delphi Pro, rather than told their connector is broken.

### Changed
- Getting updates shows where **Manage marketplaces** and **Check for updates** are.

## [0.1.11] - 2026-12-16

### Fixed
- The Delphi marketplace no longer syncs with a warning ("1 with warnings"). The plugin listed its privacy policy in a field Claude doesn't read; the link stays in the README.

### Changed
- Getting updates gives the exact steps: Add → Manage marketplaces → delphi-for-claude → ⋯ → Check for updates.

## [0.1.10] - 2026-12-16

### Changed
- The plugin's home moved to https://github.com/delphidigital/delphi-for-claude, so Claude lists it as "From delphi-for-claude". Links to the old address redirect.

## [0.1.9] - 2026-12-16

### Fixed
- The Macro Regime widget always shows the live regime and score from Delphi Markets (the same number as delphidigital.io/markets). A widget could previously show a score taken from the latest research note, which can be days old. If you built the widget before, ask Claude to rebuild it.

### Changed
- A step-by-step example of adding the Macro Regime widget to an iPhone, including how to pick it and change its size.
- The install notes no longer mention turning off a hand-added Delphi connector, since none was ever offered to members.

## [0.1.8] - 2026-12-16

### Fixed
- Claude uses the Delphi plugin's own connector, even if you have other connectors with "Delphi" in the name. It no longer tries to sign in to one of those instead.

### Changed
- The install steps suggest turning off any Delphi connector you added by hand before, since the plugin brings its own.

## [0.1.7] - 2026-12-16

### Fixed
- The install steps no longer tell you to turn on **Sync automatically**. It only works when the Claude GitHub App has access to this repository, which members can't grant. To update, use **Check for updates** in the Delphi marketplace's menu.

## [0.1.6] - 2026-12-16

### Changed
- The install steps show the **Add marketplace** dialog: paste the URL, turn on **Sync automatically** (it starts off), then click **Sync**.

## [0.1.5] - 2026-12-16

### Changed
- The install steps show where to find **Add marketplace** on Claude's Plugins page.

## [0.1.4] - 2026-12-16

### Changed
- Install steps say up front to install from a computer (claude.ai or the desktop app). You can't add plugins from the Claude phone app, but once installed, Delphi works there too.

## [0.1.3] - 2026-12-16

### Changed
- Docs: a widget guide, how to get updates, and this changelog.

## [0.1.2] - 2026-12-16

### Changed
- Free members now get the current Macro Regime everywhere they already see it on delphidigital.io: in `/delphi-brief`, in "Alert me when the macro regime changes" and in the Macro Regime widget. The five scores behind it (Liquidity, Policy, Growth, Inflation, Positioning) stay Pro.

### Fixed
- A free account no longer gets told the Macro Regime widget needs Delphi Pro.

## [0.1.1] - 2026-12-16

### Added
- Install the plugin in Claude Code with one line.
- The Delphi icon in the plugin list, and a link to Delphi's privacy policy.

### Changed
- Asking "What does Delphi think about X?" now favours Delphi's latest research, not just the closest match, and shows how a view changed over time with dates.
- Delphi's own positioning (for example "we'd add when the regime score clears 33") is always attributed to Delphi, never presented as advice to you.
- The regime-change alert tells you it repeats each day until you ask Claude to re-arm it for the new regime.

### Fixed
- Answers link each Report, Note and episode to its page on delphidigital.io, and label links an analyst shared from elsewhere as outside sources.
- `/delphi-brief` no longer claims that Watchlist items have news when Delphi hasn't marked them as updated. (Pro)

## [0.1.0] - 2026-12-16

### Added
- The Delphi connector: sign in with your Delphi account to use Delphi research in Claude on web, desktop and mobile.
- Ask "What does Delphi think about X?", "Summarize this Delphi report" or "How has Delphi's view on X changed?" and get answers from Delphi's published research, linked to the reports.
- `/delphi-brief` or "Catch me up on Delphi": new research you haven't read, plus the regime, House View (Pro) and Watchlist (Pro).
- "Send me my Delphi brief every morning": a daily brief on a schedule.
- "Alert me when the macro regime changes": a daily check that messages you when the regime flips.
- "Make me a Delphi macro regime widget": a Home Screen widget for iPhone, iPad or Android.
- Ground rules for every answer: Delphi's views attributed and linked, no invented reports, and no buy or sell advice.

[0.1.15]: https://github.com/delphidigital/delphi-for-claude/compare/v0.1.14...v0.1.15
[0.1.14]: https://github.com/delphidigital/delphi-for-claude/compare/v0.1.13...v0.1.14
[0.1.13]: https://github.com/delphidigital/delphi-for-claude/compare/v0.1.12...v0.1.13
[0.1.12]: https://github.com/delphidigital/delphi-for-claude/compare/v0.1.11...v0.1.12
[0.1.11]: https://github.com/delphidigital/delphi-for-claude/compare/v0.1.10...v0.1.11
[0.1.10]: https://github.com/delphidigital/delphi-for-claude/compare/v0.1.9...v0.1.10
[0.1.9]: https://github.com/delphidigital/delphi-for-claude/compare/v0.1.8...v0.1.9
[0.1.8]: https://github.com/delphidigital/delphi-for-claude/compare/v0.1.7...v0.1.8
[0.1.7]: https://github.com/delphidigital/delphi-for-claude/compare/v0.1.6...v0.1.7
[0.1.6]: https://github.com/delphidigital/delphi-for-claude/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/delphidigital/delphi-for-claude/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/delphidigital/delphi-for-claude/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/delphidigital/delphi-for-claude/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/delphidigital/delphi-for-claude/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/delphidigital/delphi-for-claude/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/delphidigital/delphi-for-claude/releases/tag/v0.1.0
