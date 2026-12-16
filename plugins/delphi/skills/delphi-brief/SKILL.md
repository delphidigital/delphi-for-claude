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
- `get_personalized_content`: research the person hasn't read yet (available to all members).
- `get_markets_dashboard`: Macro Regime and supporting scores (Pro).
- `get_markets_house_view`: current House View (Pro).
- `list_markets_watchlist`: what Delphi is watching (Pro).

Write it in this order, short enough to read in under two minutes:
1. **Regime:** the label in words (e.g. "Risk-off") and the `latest_100` score out of 100, with its date. The headline is its own series, not an average of the component scores. Mention the component scores only when one moved meaningfully or stands out.
2. **House view:** 2–3 sentences, with a link.
3. **New for you:** the 3–6 most relevant unread reports: title (linked), one line on the argument, publish date.
4. **On the watchlist:** only items with new developments or new research.

Skip any Pro section that's unavailable, and say once at the end that Watchlist, House View and Macro Regime are part of Delphi Pro.

## Daily brief on a schedule
When the person asks for the brief every day (or weekly), create a scheduled task with the session's scheduling tools. Its prompt is a standalone instruction to produce the Delphi brief as described above, using the Delphi connector. Ask what time they want it, in their time zone if it isn't known. Keep the instruction free of anything the person has said privately.

## Regime-change alert (Pro)
Phone widgets can't send notifications, so a scheduled check covers this:
1. Call `get_markets_dashboard` now and read the current `macro_regime` label (and `label4`, if present).
2. Create a daily scheduled task (after the regime's daily update, e.g. mid-morning US Eastern) whose prompt says:
   - Call `get_markets_dashboard` from the Delphi connector.
   - Compare the `macro_regime` label with **<current label, written in>**.
   - If it's the same, end quietly with a one-line note and send no notification-worthy summary.
   - If it changed, send a short alert with the old and new regime, the new score out of 100, its date, and the component scores. Then tell the person this alert is now armed for the old regime, and offer to re-arm it for the new one.
3. Tell the person which regime the alert is watching, and that each time it fires they can ask Claude to re-arm it for the new regime.
