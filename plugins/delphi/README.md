# Delphi for Claude

The official Delphi Digital plugin for Claude. Ask what Delphi thinks about any topic, catch up on research you haven't read, and keep the Macro Regime on your Home Screen, in Claude on web, desktop and mobile.

## What's new

- **0.1.8:** Claude uses the Delphi plugin's own connector, even if you have other connectors with Delphi in the name. [Changelog](https://github.com/delphidigital/claude-plugin/blob/main/CHANGELOG.md#018---2026-12-16)
- **0.1.7:** how to get updates: use **Check for updates** in the Delphi marketplace's menu. [Changelog](https://github.com/delphidigital/claude-plugin/blob/main/CHANGELOG.md#017---2026-12-16)
- **0.1.6:** a picture of the **Add marketplace** dialog. [Changelog](https://github.com/delphidigital/claude-plugin/blob/main/CHANGELOG.md#016---2026-12-16)

## What you can do

| Ask Claude… | What happens | Plan |
|---|---|---|
| "What does Delphi think about Solana?" | Answers from Delphi's published research, with links to the reports | Free |
| "Summarize this Delphi report" / "How has Delphi's view on ETH changed?" | Report summaries and how views changed over time | Free |
| `/delphi-brief` or "Catch me up on Delphi" | Regime, house view and new research you haven't read | Free (house view and watchlist need Pro) |
| "Send me my Delphi brief every morning" | A daily scheduled brief | Free (Pro sections need Pro) |
| "Alert me when the macro regime changes" | A daily check that messages you when the regime flips | Free |
| "Make me a Delphi macro regime widget" | A Home Screen widget for iPhone/iPad (iOS 26.4+) or Android | Free (the five supporting scores need Pro) |

## Install

**Install from a computer first.** You can't add plugins from the Claude phone app. Install and connect Delphi once at claude.ai or in the desktop app, and it then works in the phone app too.

1. On your computer, in Claude (claude.ai or the desktop app), open **Customize → Plugins → Add → Add marketplace**.

   <img src="https://raw.githubusercontent.com/delphidigital/claude-plugin/main/docs/images/add-marketplace.png" alt="The Add button on Claude's Plugins page, opened to show Add marketplace at the bottom of the menu" width="260">

2. Paste `https://github.com/delphidigital/claude-plugin` as the URL and click **Sync**. Leave **Sync automatically** off: it needs the Claude GitHub App to have access to this repository, which only Delphi can grant. You'll get updates with **Check for updates** instead (see [Getting updates](#getting-updates)).

   <img src="https://raw.githubusercontent.com/delphidigital/claude-plugin/main/docs/images/add-marketplace-dialog.png" alt="The Add marketplace dialog with the Delphi repository URL filled in and the Sync button" width="420">

3. Find **Delphi** and click **Install**.
4. **Connect your Delphi account.** Installing doesn't sign you in. Open the Delphi plugin's **Connectors** tab, click **Connect**, and sign in with the Delphi account you use on the website. If sign-in loops, remove the connector and add it again.

   Already added a Delphi connector by hand (for example "Delphidigital MCP")? Turn it off in **Settings → Connectors**. The plugin brings its own, and two copies can confuse Claude.
5. **On your phone,** open the Claude app and start a new chat. Delphi is ready to use there too.

**In Claude Code**, install in one step (Claude Code 2.1.275 or later):

```
/plugin install delphi --marketplace delphidigital/claude-plugin
```

Then run `/mcp`, choose the Delphi server and sign in with your Delphi account.

## Widgets

| Name | What it shows | Plan | Ask Claude |
|---|---|---|---|
| Macro Regime | Delphi's market regime (risk-on/risk-off) with its 0–100 score, plus the Liquidity, Policy, Growth, Inflation and Positioning scores | Free (the five scores need Pro) | "Make me a Delphi macro regime widget" |

**Getting a widget on your phone**

1. Install the plugin from a computer first (see [Install](#install)). Then ask Claude for the widget in any chat (web, desktop or mobile).
2. Open that chat in the latest Claude app on your phone (iPhone/iPad needs iOS 26.4+; Android is supported).
3. Long-press your Home Screen → **Edit** → **Add Widget** → **Claude**, and pick it.

Widgets refresh on their own using your Delphi connection. If one stops updating, reconnect Delphi in the plugin's **Connectors** tab.

- **New widgets:** when we release one, update the plugin (see [Getting updates](#getting-updates)), then ask Claude for it by name.
- **Design updates:** widgets already on your phone don't change when the plugin updates. Ask Claude to rebuild one to get the latest design.
- **Alerts:** widgets can't send notifications. To be told when the regime flips, ask "Alert me when the macro regime changes".

## Getting updates

- **In Claude:** Customize → Plugins → open the Delphi marketplace's menu → **Check for updates**. Do this when we announce a new version, or any time you want the latest.
- **In Claude Code:** run `claude plugin update delphi@delphi-digital`, then `/reload-plugins` in any open session (or restart Claude Code).

See what changed in the [changelog](https://github.com/delphidigital/claude-plugin/blob/main/CHANGELOG.md).

## Plans

Free Delphi accounts get search, full research reports, the research catch-up and the current Macro Regime. Delphi Pro adds the Watchlist, the House View and the five scores behind the regime (Liquidity, Policy, Growth, Inflation, Positioning). See [delphidigital.io](https://delphidigital.io); for connector help, see [delphidigital.io/connect](https://delphidigital.io/connect).

## Not investment advice

Delphi research is for information only and is not personal financial, investment or trading advice.

## Privacy

The plugin connects Claude to your Delphi account. See Delphi's [privacy policy](https://delphidigital.io/privacy-policy).

---

Maintained by Delphi Digital. Developers: see [CONTRIBUTING.md](https://github.com/delphidigital/claude-plugin/blob/main/CONTRIBUTING.md).
