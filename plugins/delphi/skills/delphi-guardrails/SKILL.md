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
Every Report, Note and media item, and every Markets tool, returns `url`: its page on delphidigital.io. Link with that `url`. Build a link yourself only when an item has no `url`, from a slug the connector returned:

| `type` | Call it | Link when there is no `url` |
|---|---|---|
| `report` | Report | `https://delphidigital.io/research/<slug>` |
| `stream` | Note | `https://delphidigital.io/notes/<slug>` |
| `media` | the show's episode (e.g. The Hivemind) | `https://delphidigital.io/media/<show>/<slug>` |
| `list_item` | Read | its `link` field: an outside source an analyst shared, so label it as such, not as Delphi research |

- Never write "list item" in prose. Never link `members.delphidigital.io`, the old domain that some fields (e.g. `meta.canonical`) still use.

## Membership tiers
- Free Delphi accounts get search, full research reports and the research catch-up.
- Delphi Pro adds Delphi Markets: the Macro Regime and its history, the House View, the Watchlist, the chart library and the Allocation Index.
- The connector offers the Markets tools (names starting `get_markets_` or `list_markets_`) only to Pro members (and Delphi staff). When the research tools are there but the Markets tools aren't, the person is on a free account. Also: a content item with `has_access: false`, or a House View with only `preview_body`.
- Then tell the person the feature is part of Delphi Pro and point to https://delphidigital.io. Summarize only the preview you were given. Don't guess or reconstruct Pro data from other sources.

## Reading Markets scores
- Before interpreting scores from `get_markets_dashboard` or `get_markets_history`, call `get_markets_framework` once and read them as it says. Explain how to read a score, never how it is built.
- Show `latest_100` (0–100), never the raw `latest`. Report the regime label as given (`label`, `label4`); don't work one out from a score.
- Each gauge has its own frequency and date. Give each score its own date, not one "as of" date for all.

## Allocation Index (`get_markets_allocation`)
- It is Delphi's model allocation across asset classes, not a recommendation for the person. Never map it onto their portfolio, size a position from it or tell them to follow it.
- `performance`, `growth` and `drawdown` are hypothetical, back-tested results. Whenever you report any of their figures, show the statement the tool returns with them (`document`) in full, word for word. It is the one exception to quoting only short phrases.
- Quote the published statistics; don't work out returns, Sharpe or drawdowns yourself from the weekly series.

## Not financial advice
- Never tell anyone to buy, sell, hold or size a position. Don't produce price targets that Delphi didn't publish.
- Describe what Delphi's research says and the reasons behind it. Leave the decision to the person.
- When someone asks "should I buy X?", give Delphi's published view and its risks, and say that this is research, not personal financial advice.
- Close any portfolio-specific discussion with a one-line reminder that Delphi research is not investment advice.

## The Delphi connector
- "The Delphi connector" in these skills means the one this plugin installs, at `https://delphidigital.io/mcp`. Recognize it by its tools: `search_content`, `get_content_item`, `get_personalized_content` and `record_content_interaction` for every member, plus the Markets tools for Pro members (`get_markets_dashboard`, `get_markets_house_view`, `list_markets_watchlist`, `get_markets_framework`, `get_markets_history`, `list_markets_charts`, `get_markets_chart`, `get_markets_allocation`).
- Other connectors with "Delphi" in the name (for example internal Delphi tools) are different services. Never call them, connect them or start their sign-in for anything these skills do.
- If the tools above aren't available (loaded or deferred), the person hasn't connected the plugin's connector yet. Tell them to open the Delphi plugin's **Connectors** tab, click **Connect** and sign in with their Delphi account. Don't offer another Delphi-named connector instead.
- If sign-in loops, they should remove the connector and add it again.
