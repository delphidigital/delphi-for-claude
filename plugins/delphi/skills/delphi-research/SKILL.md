---
name: delphi-research
description: >
  This skill should be used when the user asks "what does Delphi think about X", "what's
  Delphi's view on…", "has Delphi written about…", "find Delphi research on…", "summarize
  this Delphi report", "explain this report", or "how has Delphi's view on X changed", or
  otherwise wants answers grounded in Delphi Digital's published research.
---

# Ask Delphi

Answer questions from Delphi Digital's published research through the Delphi connector. Follow the **delphi-guardrails** skill throughout.

## Workflow

1. **Search.** Call `search_content` with the topic, asset or ticker. Make 2–3 searches with different phrasings when the first is thin (e.g. "Solana", "SOL", "Solana DeFi"). Prefer the most recent results.
2. **Read.** Open the 2–4 most relevant items in full with `get_content_item`. Don't answer from search snippets alone when the full report is available.
3. **Add the house view (Pro).** When the question is about markets, positioning or the macro outlook, also call `get_markets_house_view` and, if relevant, `list_markets_watchlist`. When these return a preview or nothing, note that they're part of Delphi Pro and continue.
4. **Answer.**
   - Lead with Delphi's view in 1–3 sentences.
   - Follow with the key arguments, the risks or counterpoints Delphi raises, and what would change the view.
   - Where reports disagree or the view has changed over time, show that, with dates.
   - Link each report you used by its title.
5. **Record interest (optional).** When the person opens or asks for a specific report, call `record_content_interaction` for that item, if available, so their personalized catch-up improves.

## Variants

- **"Summarize / explain this report"**: get the item, then give the thesis, the 3–5 main claims, the evidence, the risks, and what would invalidate it. Match the depth the person asks for (ELI5 through analyst-level).
- **"How has Delphi's view changed?"**: search across time, order the sources by date, and describe the arc. Name the report where each shift happened.
- **"Compare X and Y"**: search each separately, then compare Delphi's stance on each side by side.

## When there's nothing
If Delphi hasn't covered the topic, say so in one line. Offer the closest related Delphi coverage, or a general answer that is clearly labeled as not from Delphi.
