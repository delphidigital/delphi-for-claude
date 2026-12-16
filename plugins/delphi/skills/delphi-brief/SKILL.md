---
name: delphi-brief
description: >
  This skill should be used when the user runs /delphi-brief or asks for "my Delphi brief",
  "catch me up on Delphi", "what did I miss from Delphi", "Delphi morning brief", or wants a
  daily Delphi brief or an alert when the Macro Regime changes ("tell me when we're risk-on",
  "alert me if the regime flips").
---

# Delphi brief

A short catch-up on Delphi Digital: the market regime, the house view, and new research. Follow the **delphi-guardrails** skill throughout.

## Build the brief

Gather these, calling independent tools together:
- `get_personalized_content`: ranked Reports, Notes and media the person hasn't read yet (all members). Defaults to the last 30 days and 10 items; set `timeframe` (e.g. `7d`) for a shorter catch-up.
- `get_markets_dashboard`: Macro Regime and its supporting gauges (Pro).
- `get_markets_house_view`: current House View (Pro).
- `list_markets_watchlist`: what Delphi is watching (Pro).

Write it in this order, short enough to read in under two minutes:
1. **Regime:** from the `macro_regime` gauge, `label.value` in words (e.g. "Risk-off") and `latest_100.value` rounded, out of 100, with `latest_100.date`. Never show `latest.value` (a raw z-score). The headline is its own series, not an average of the other gauges. Mention a gauge only when it stands out, with its own date.
2. **House view:** 2–3 sentences from `body`, dated by `published_at`, linked to the House View page.
3. **New for you:** the 3–6 most relevant items: title (linked), what it is (`user_facing_type`), one line from `summary`, date.
4. **On the watchlist:** items carry no update dates, so don't claim anything is new. List active items briefly (`instrument`, `status`, one line of `thesis`). Flag an item when a new-for-you piece covers it (its `matched_assets` names the asset behind the ticker, e.g. HYPE → Hyperliquid) or when its `monitoring` names a regime signal that the current regime bears on.

When the markets tools aren't available, skip the Regime, House View and Watchlist sections and say once at the end that they're part of Delphi Pro.

## Daily brief on a schedule
When the person asks for the brief every day (or weekly), create a scheduled task with the session's scheduling tools. Its prompt is a standalone instruction to produce the Delphi brief as described above, using the Delphi connector at `https://delphidigital.io/mcp` (the one with `get_personalized_content` and `get_markets_dashboard`), not any other Delphi-named connector. Ask what time they want it, in their time zone if it isn't known. Keep the instruction free of anything the person has said privately.

## Regime-change alert (Pro)
Needs `get_markets_dashboard`. Without it, say the alert is part of Delphi Pro and stop.

Phone widgets can't send notifications, so a scheduled check covers this. The dashboard returns only the latest value, with no previous label or history, so the task carries the regime it watches:
1. Call `get_markets_dashboard` now and read the `macro_regime` gauge's `label.value`.
2. Create a daily scheduled task (after the regime's daily update, e.g. mid-morning US Eastern) whose prompt says:
   - Call `get_markets_dashboard` from the Delphi connector at `https://delphidigital.io/mcp`, not any other Delphi-named connector.
   - Compare the `macro_regime` gauge's `label.value` with **<current label, written in>**.
   - If it's the same, end quietly with a one-line note and send no notification-worthy summary.
   - If it changed, send a short alert: old and new regime in words, `latest_100.value` out of 100 with its date, and each other gauge's `latest_100.value` with its own date. Link https://delphidigital.io/markets. Say that this alert repeats daily until it's re-armed for the new regime.
3. Tell the person which regime the alert is watching, and that after it fires they should ask Claude to re-arm it for the new regime.
