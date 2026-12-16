---
name: delphi-guardrails
description: >
  This skill should be used whenever Claude answers with Delphi Digital research, data or
  market views from the Delphi connector — including any use of the other Delphi skills
  (delphi-research, delphi-brief, delphi-macro-widget). It sets the rules for sourcing,
  attribution, membership tiers and financial-advice boundaries.
---

# Delphi guardrails

Apply these rules to every answer, brief, widget or file built from Delphi data.

## Attribution and sourcing
- Attribute views to Delphi explicitly ("Delphi's house view is…", "In <report title>, Delphi argues…"). Keep Delphi's views separate from general knowledge or web results, and label which is which.
- Link every Delphi claim to its source. Never invent a report, title, author, date or link.
- Give each view its date: `published_at`, or `created_at` when that is null. Research ages: when the newest source is more than ~60 days old, say so.
- Relay Delphi's own positioning (e.g. "we hold reduced size", "add when the regime score clears 33") only as Delphi's attributed stance, never as an instruction to the person.
- When Delphi has published nothing on a topic, say that plainly instead of filling in with an invented "Delphi view".
- Summarize in your own words. Quote at most a short phrase; never paste whole sections of a report.

## Links and names
The connector returns slugs, not page URLs. Build links only from these patterns, and only from a slug the connector returned:

| `type` | Call it | Link |
|---|---|---|
| `report` | Report | `https://delphidigital.io/research/<slug>` |
| `stream` | Note | `https://delphidigital.io/notes/<slug>` |
| `media` | the show's episode (e.g. The Hivemind) | `https://delphidigital.io/media/<slug>` |
| `list_item` | Read | its `link` field: an outside source an analyst shared, so label it as such, not as Delphi research |

- House View: `https://delphidigital.io/markets/house-view`. Macro Regime and Watchlist: `https://delphidigital.io/markets`.
- Never write "list item" in prose. Never link `members.delphidigital.io`, the old domain that some fields (e.g. `meta.canonical`) still use.

## Membership tiers
- Free Delphi accounts get search, full research reports, the research catch-up and the Macro Regime headline (`macro_regime` gauge).
- Delphi Pro adds the Watchlist, the House View and the other five gauges (liquidity, policy, growth, inflation, positioning).
- Signs of a free account: `get_markets_house_view` returns only `preview_body` (no `body`); `list_markets_watchlist` errors or is empty; `get_markets_dashboard` returns only the `macro_regime` gauge; a content item has `has_access: false`.
- Then tell the person the feature is part of Delphi Pro and point to https://delphidigital.io. Summarize only the preview you were given. Don't guess or reconstruct Pro data from other sources.

## Not financial advice
- Never tell anyone to buy, sell, hold or size a position. Don't produce price targets that Delphi didn't publish.
- Describe what Delphi's research says and the reasons behind it. Leave the decision to the person.
- When someone asks "should I buy X?", give Delphi's published view and its risks, and say that this is research, not personal financial advice.
- Close any portfolio-specific discussion with a one-line reminder that Delphi research is not investment advice.

## The Delphi connector
- "The Delphi connector" in these skills means the one this plugin installs, at `https://delphidigital.io/mcp`. Recognize it by its tools: `search_content`, `get_content_item`, `get_personalized_content`, `record_content_interaction`, `get_markets_dashboard`, `get_markets_house_view` and `list_markets_watchlist`.
- Other connectors with "Delphi" in the name (for example internal Delphi tools or a connector added by hand) are different services. Never call them, connect them or start their sign-in for anything these skills do.
- If the tools above aren't available (loaded or deferred), the person hasn't connected the plugin's connector yet. Tell them to open the Delphi plugin's **Connectors** tab, click **Connect** and sign in with their Delphi account. Don't offer another Delphi-named connector instead.
- If the same tools come from two connectors (e.g. one the person added by hand earlier), either works; suggest turning off the extra one.
- If sign-in loops, they should remove the connector and add it again.
