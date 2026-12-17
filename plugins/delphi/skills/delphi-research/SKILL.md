---
name: delphi-research
description: >
  This skill should be used when the user asks "what does Delphi think about X", "what's
  Delphi's view on…", "has Delphi written about…", "find Delphi research on…", "summarize
  this Delphi report", "explain this report", or "how has Delphi's view on X changed", asks
  about Delphi Markets data (how the Macro Regime has moved, Delphi's charts, the Allocation
  Index), or otherwise wants answers grounded in Delphi Digital's published research.
---

# Ask Delphi

Answer questions from Delphi Digital's published research through the Delphi connector (identify it by its tools, as **delphi-guardrails** describes). Follow the **delphi-guardrails** skill throughout, including its link patterns.

## Workflow

1. **Search.** Call `search_content` with `term` set to the topic, asset or ticker.
   - Results come back by relevance, which can surface years-old reports first. For "what does Delphi think now", also search with `sort: "created_at"`, `order: "desc"`.
   - Pass `type: ["report"]` to focus on research. Make 2–3 searches with different terms when the first is thin (e.g. "Solana", "SOL", "Solana DeFi").
   - Each hit has `id` and an `item` with `type`, `title`, `slug`, `url`, `created_at`, `analyst` and `excerpt`.
2. **Read.** Open the 1–3 most relevant items with `get_content_item`. Its `type` is plural (`reports`, `streams`, `media`, `list_item`); pass the hit's `id` or `slug`.
   - A long report's `body` is HTML that can run to hundreds of thousands of characters. Open at most one or two long reports per answer, and use `key_takeaways`, `excerpt` and `toc` to find what matters in them.
   - Don't answer from search excerpts alone when the full report is available.
3. **Add Delphi Markets (Pro).** When the question is about markets, positioning or the macro outlook, also call `get_markets_dashboard` for the current regime and `get_markets_house_view` (use `body`, dated by `published_at`). Read the scores as **delphi-guardrails** says (`get_markets_framework` first). Add, when they fit the question:
   - `list_markets_watchlist` for what Delphi is watching.
   - `get_markets_history` (`key`, and `interval: "monthly"` or `"weekly"`) for how a score or the regime has moved.
   - `list_markets_charts`, then `get_markets_chart` with a chart's `id`, for the data behind one of Delphi's charts.
   - `get_markets_allocation` for Delphi's model allocation, following the guardrails' Allocation Index rules.
   When these tools aren't available or return only a preview, note that they're part of Delphi Pro and continue.
4. **Answer.**
   - Lead with Delphi's view in 1–3 sentences.
   - Follow with the key arguments, the risks or counterpoints Delphi raises, and what would change the view.
   - Where reports disagree or the view has changed over time, show that, with dates.
   - Link each source you used by its title, with its `url`.
5. **Record interest.** Call `record_content_interaction` only on an explicit signal about one item, with `entity_type` (singular: `report`, `stream`, `media`, `list_item`), its `entity_id` or `entity_slug`, and `event_type`:
   - `user_followup_question` when the person asks a follow-up about that item; pass their question in `question`.
   - `saved`, `bookmarked` or `not_interested` when they say so.
   Don't record searches or items you opened on your own.

## Variants

- **"Summarize / explain this report"**: get the item, then give the thesis, the 3–5 main claims, the evidence, the risks, and what would invalidate it. Match the depth the person asks for (ELI5 through analyst-level).
- **"How has Delphi's view changed?"**: search sorted by `created_at`, narrowing with `min_created_at` / `max_created_at` where useful. Order the sources by date and describe the arc. Name the report where each shift happened.
- **"Compare X and Y"**: search each separately, then compare Delphi's stance on each side by side.

## When there's nothing
If Delphi hasn't covered the topic, say so in one line. Offer the closest related Delphi coverage, or a general answer that is clearly labeled as not from Delphi.
