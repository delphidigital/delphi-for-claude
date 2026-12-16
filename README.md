# Delphi for Claude

The official Delphi Digital plugin for Claude. Bring Delphi research into Claude on web, desktop and mobile.

## What you can do

| Ask Claude… | What happens | Plan |
|---|---|---|
| "What does Delphi think about Solana?" | Answers from Delphi's published research, with links to the reports | Free |
| "Summarize this Delphi report" / "How has Delphi's view on ETH changed?" | Report summaries and how views changed over time | Free |
| `/delphi-brief` or "Catch me up on Delphi" | Regime, house view and new research you haven't read | Free (house view and watchlist need Pro) |
| "Send me my Delphi brief every morning" | A daily scheduled brief | Free (Pro sections need Pro) |
| "Alert me when the macro regime changes" | A daily check that messages you when the regime flips | Free |
| "Make me a Delphi macro regime widget" | A Home Screen widget for iPhone/iPad (iOS 26.4+) or Android | Free (the five supporting gauges need Pro) |

Free accounts get search, full research reports, the research catch-up and the current Macro Regime. Delphi Pro adds the Watchlist, the House View and the five gauges behind the regime (liquidity, policy, growth, inflation, positioning). See [delphidigital.io](https://delphidigital.io).

## Install

1. In Claude (claude.ai or the desktop app), open **Customize → Plugins**.
2. Choose **Add → Add marketplace** and paste `https://github.com/delphidigital/claude-plugin`.
3. Find **Delphi** and click **Install**.
4. **Connect your Delphi account.** Installing doesn't sign you in. Open the Delphi plugin's **Connectors** tab, click **Connect**, and sign in with the same Delphi account you use on the website.

That's it. The plugin works in chat on web, desktop and mobile.

**In Claude Code**, install in one step (Claude Code 2.1.275 or later):

```
/plugin install delphi --marketplace delphidigital/claude-plugin
```

Then run `/mcp`, choose the Delphi server and sign in with your Delphi account.

If sign-in loops, remove the connector and add it again. For connector help, see [delphidigital.io/connect](https://delphidigital.io/connect).

## Widget on your phone

Ask "make me a Delphi macro regime widget" in any chat. If you asked from a computer, open that chat in the latest Claude app on your phone. Then add the widget from your Home Screen (long-press → Edit → Add Widget → Claude).

## Not investment advice

Delphi research is for information only and is not personal financial, investment or trading advice.

## Privacy

The plugin connects Claude to your Delphi account. See Delphi's [privacy policy](https://delphidigital.io/privacy-policy).

## Repository layout

```
.claude-plugin/marketplace.json   # marketplace listing
plugins/delphi/
  .claude-plugin/plugin.json      # plugin manifest
  .mcp.json                       # Delphi connector (https://delphidigital.io/mcp)
  skills/
    delphi-guardrails/            # sourcing, tiers, not-advice rules
    delphi-research/              # "What does Delphi think about X?"
    delphi-brief/                 # /delphi-brief, daily brief, regime alert
    delphi-macro-widget/          # Home Screen widget
```

To release a change: edit the skills, bump `version` in `plugins/delphi/.claude-plugin/plugin.json`, and push.
