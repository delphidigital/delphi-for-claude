# Contributing

How Delphi developers maintain the Delphi plugin marketplace for Claude. The member-facing guide is [README.md](README.md).

## Repo layout

```
.claude-plugin/marketplace.json     # the marketplace listing ("delphi-digital"); must stay at the repo root
plugins/<name>/                     # one folder per plugin; today only plugins/delphi/
  .claude-plugin/plugin.json        # plugin manifest: name, version, description
  .claude-plugin/icon.png           # listing icon (square PNG, 512–2048 px)
  .mcp.json                         # the Delphi connector, https://delphidigital.io/mcp
  README.md                         # identical copy of the root README.md
  skills/<skill-name>/SKILL.md      # one folder per skill
CHANGELOG.md                        # member-facing release notes
docs/images/                        # README images; link them by raw.githubusercontent.com URL so both README copies show them
```

The `delphi` plugin's skills:

| Skill | Does |
|---|---|
| `delphi-guardrails` | Rules every other skill follows: attribution, links, Free vs Pro, reading Markets scores, the Allocation Index, no buy/sell advice, connector troubleshooting |
| `delphi-research` | "What does Delphi think about X?", report summaries, how views changed |
| `delphi-brief` | `/delphi-brief`, the daily brief, the regime-change alert |
| `delphi-macro-widget` | The Macro Regime Home Screen widget |

## Skills vs. plugins

Prefer adding a skill to the existing `delphi` plugin. Members get new skills automatically when they update.

A new plugin in the marketplace needs every member to install it by hand. Create one only for something a different audience opts into on purpose. If you do:
- add a new folder under `plugins/` with its own `.claude-plugin/plugin.json` and `README.md`
- add an entry to the root `.claude-plugin/marketplace.json`
- post a member announcement telling people to install it

## Adding a skill

- The folder name equals `name` in the frontmatter (kebab-case).
- Write the `description` in the third person ("This skill should be used when…") with the phrases members will actually say. Don't overlap another skill's triggers.
- Write the body in the imperative, under ~2,000 words. Put detail in `references/` next to `SKILL.md`.
- Name the exact Delphi MCP tools it calls and which response fields to show. Check them against the live connector, not from memory: field names, `type` values and plural/singular forms differ between tools.
- Say which data is Pro-only and what to do when it's missing. Tiers come from hydra's MCP code, so check there, not the website: `Hydra.Mcp.Markets.allowed?/1` lists the markets tools only for Pro members and staff, even though delphidigital.io shows free accounts the regime.
- Follow `delphi-guardrails`: attribute and link Delphi views using its link patterns, never invent reports, no buy/sell advice.

## Adding a widget

Create a new skill at `plugins/delphi/skills/delphi-<name>-widget/SKILL.md`, using `delphi-macro-widget` as the template.

The skill must:
- check that Delphi tools are available, and if not, send the member to the plugin's **Connectors** tab
- load `anthropic-skills:iphone-widget-builder` or `anthropic-skills:android-widget-builder`, and defer to it for building, checks and publishing
- name the exact Delphi MCP tool(s) and response fields to display, and how to format them (e.g. `latest_100`, not the raw `latest` value)
- handle Pro-only data: if the tool isn't available or the data is missing, say it's part of Delphi Pro, and offer a free alternative widget if one exists
- give the design: the hero value, what small/medium/large each add, color meaning, and a refresh interval matched to how often the data changes
- link items to their Delphi page URLs and follow `delphi-guardrails`

Constraints: one connector per widget (Delphi), no notifications, no settings screen, refresh on a schedule or by tapping refresh.

Test: build it from a free and a Pro account, place it on a real phone, and confirm it refreshes the next day.

Docs: add a row to the README's widgets table and a CHANGELOG entry ("Added: <Name> widget", with "(Pro)" if it needs Pro).

## Versioning

Semantic versioning, in `plugins/delphi/.claude-plugin/plugin.json`:
- **Patch** (0.1.x): wording and docs fixes.
- **Minor** (0.x.0): a new skill or widget.
- **Major** (x.0.0): a removed skill or a breaking change.

Every plugin change must bump the version, or members won't receive it.

Keep `plugin.json` to keys Claude recognises. Claude strips any other key and shows members a "with warnings" badge on the marketplace. `privacyPolicyUrl` is one of these, so the privacy link lives in the README's Privacy section, which `claude plugin validate` also accepts.

A release that changes `plugin.json` beyond `version`, or `.mcp.json`, makes Claude show members a notice after they update ("Executable files or settings may differ from the version you were using"). Releases that only change skills, docs and `version` sync with no notice. Avoid manifest changes you don't need, and mention it in the announcement when you do.

Members don't receive updates on their own. Claude's **Sync automatically** needs the Claude GitHub App to have access to this repository, and members can't grant that, so they update only when they click **Check for updates**. Announce every release that changes what members see.

## Release checklist

1. Bump `version` in `plugins/delphi/.claude-plugin/plugin.json`.
2. Add a CHANGELOG entry (and its compare link at the bottom). Update "What's new" (and the widgets table, if relevant) in `README.md`, then copy it to `plugins/delphi/README.md` so the two stay identical.
3. Validate:
   ```
   claude plugin validate plugins/delphi/.claude-plugin/plugin.json
   claude plugin validate .claude-plugin/marketplace.json
   cmp README.md plugins/delphi/README.md
   ```
4. Test the changed skills on a free and a Pro Delphi account.
5. Commit, tag `vX.Y.Z`, and push the branch and the tag.
6. In Claude, run **Check for updates** (Add → Manage marketplaces → delphi-for-claude → ⋯) and confirm it syncs with no warnings and **Files** shows the new version.
7. Post the member announcement: "Update the Delphi plugin (Customize → Plugins → Add → Manage marketplaces → delphi-for-claude → ⋯ → Check for updates), then ask Claude to …"
