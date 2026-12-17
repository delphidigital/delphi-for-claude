---
name: delphi-macro-widget
description: >
  This skill should be used when the user asks for a "Delphi widget", "macro regime widget",
  "risk-on/risk-off widget", "Delphi Markets widget" or "House View widget", or for a phone
  Home Screen widget that shows Delphi Digital data.
---

# Delphi Macro Regime widget

Builds a phone Home Screen widget showing Delphi's Macro Regime from the Delphi connector. Follow the **delphi-guardrails** skill throughout. The Macro Regime is part of Delphi Pro.

## Before building
1. Find the Delphi connector by its tools, as **delphi-guardrails** describes (not by a connector name containing "Delphi"). If none of its tools are available (loaded or deferred), tell the person to connect it from the Delphi plugin's **Connectors** tab and stop.
   - If its research tools are there but `get_markets_dashboard` isn't, the person is on a free account: say the Macro Regime widget is part of Delphi Pro (https://delphidigital.io) and stop. Don't build it from research instead. You may offer a separate widget of their latest unread research (`get_personalized_content`).
2. Load the built-in widget skill for their device: `anthropic-skills:iphone-widget-builder` for iPhone/iPad, `anthropic-skills:android-widget-builder` for Android. Follow it for building, checks and publishing. **The data source below is fixed and overrides any data exploration it suggests.**
3. The widget uses ONE connector, the Delphi connector at `https://delphidigital.io/mcp`, and ONE data call: `get_markets_dashboard` (no arguments). Declare only that tool for the widget.
   - Never build the regime from research: no `search_content` or `get_content_item`, and no numbers, labels or "previous score" extracted from a Report or Note, by pattern or by asking Claude. Notes go stale; the dashboard is the live series.
   - Never pick another Delphi-named connector for the widget, even one the person names loosely ("the Delphi MCP").
   - Don't show portfolio weights or allocations.
4. Call `get_markets_dashboard` once now.
   - If `macro_regime` is missing or the call fails, it's a connector or data problem, not the tier: say so and stop.

## Reading `get_markets_dashboard`
The response has `gauges`, a list, `generated_at` and `url` (the Markets page). Each gauge has `key`, `name`, `frequency`, `latest` and `latest_100`.
- **Display `latest_100.value`** (0–100), rounded to a whole number. `latest.value` is the raw value (often a z-score) and is not for display.
- Some accounts also get `components`, a gauge's raw inputs. Don't show them, and don't rely on them being there.
- `macro_regime` is the hero:
  - `label.value` is the regime (`risk_off`, `risk_on`, …). Show it as words ("Risk-off").
  - `label4.value` is a finer 4-state label. Show it as a sub-label when it differs from `label`.
  - **The headline is its own series, not an average of the other gauges.** It can sit below or above every component. Never compute it from them or lay the widget out to suggest it's their sum or mean.
- Components, in this order: `liquidity`, `policy`, `growth`, `inflation`, `positioning`. Show `name` and `latest_100.value`.
- Gauges update at different speeds (`frequency`: daily / weekly / monthly), and each has its own `latest_100.date`. Don't present one "as of" date as if it applied to every row.
- Show only the gauges that come back. Never fill a missing one with a placeholder number.

## Design
- Hero: the regime word plus the score out of 100, on a 0–100 track with a dot at the score and a tick at 50 (neutral).
- Color by meaning: risk-off is muted red/coral, risk-on is green, near-neutral is gray. Pair the color with the word so it reads on tinted Home Screens.
- Small: regime + score + track. Medium: add the five component rows (name + score, aligned digits). Large: add each component as a short bar on a shared 0–100 axis.
- Refresh button in medium and larger. Refresh every few hours: the regime updates daily.
- No buy/sell wording. If the widget skill supports a tap link, point it at the response's `url` (https://delphidigital.io/markets).

## After building
Mention in one line that widgets can't send notifications, and that the person can ask for a regime-change alert (the delphi-brief skill) to be told when the regime flips.
