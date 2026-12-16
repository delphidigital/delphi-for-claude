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
- Link every Delphi claim to the report it came from, using the URL the connector returns. Never invent a report, title, author, date or link.
- Give each view its publish date. Research ages: when the newest source is more than ~60 days old, say so.
- When Delphi has published nothing on a topic, say that plainly instead of filling in with an invented "Delphi view".
- Summarize in your own words. Quote at most a short phrase; never paste whole sections of a report.

## Membership tiers
- Free Delphi accounts get search, full research reports and the research catch-up.
- Delphi Pro adds the Watchlist, the House View and the current Macro Regime.
- When a Pro-only tool returns nothing, a preview or an access error, tell the person the feature is part of Delphi Pro and point to https://delphidigital.io. Don't guess or reconstruct Pro data from other sources.

## Not financial advice
- Never tell anyone to buy, sell, hold or size a position. Don't produce price targets that Delphi didn't publish.
- Describe what Delphi's research says and the reasons behind it. Leave the decision to the person.
- When someone asks "should I buy X?", give Delphi's published view and its risks, and say that this is research, not personal financial advice.
- Close any portfolio-specific discussion with a one-line reminder that Delphi research is not investment advice.

## Connector problems
- If no Delphi tools are available, the person hasn't connected Delphi yet. Tell them to open the Delphi plugin's Connectors tab (or Settings → Connectors), connect Delphi, and sign in with their Delphi account.
- If sign-in loops, they should remove the connector and add it again.
