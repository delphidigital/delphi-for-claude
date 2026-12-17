# Delphi for Claude

The official Delphi Digital plugin for Claude. Ask what Delphi thinks about any topic, catch up on research you haven't read, and keep the Macro Regime on your Home Screen, in Claude on web, desktop and mobile.

## What's new

- **0.1.15:** if you added Delphi as a connector before installing the plugin, how to remove the duplicate. [Changelog](https://github.com/delphidigital/delphi-for-claude/blob/main/CHANGELOG.md#0115---2026-12-17)
- **0.1.14:** ask how the Macro Regime has moved, about Delphi's Markets charts, and about the Allocation Index (Pro). Links come straight from Delphi. [Changelog](https://github.com/delphidigital/delphi-for-claude/blob/main/CHANGELOG.md#0114---2026-12-17)
- **0.1.13:** pictures of the Macro Regime widget in each size. [Changelog](https://github.com/delphidigital/delphi-for-claude/blob/main/CHANGELOG.md#0113---2026-12-16)

## What you can do

| Ask Claude… | What happens | Plan |
|---|---|---|
| "What does Delphi think about Solana?" | Answers from Delphi's published research, with links to the reports | Free |
| "Summarize this Delphi report" / "How has Delphi's view on ETH changed?" | Report summaries and how views changed over time | Free |
| `/delphi-brief` or "Catch me up on Delphi" | Regime, house view and new research you haven't read | Free (regime, house view and watchlist need Pro) |
| "Send me my Delphi brief every morning" | A daily scheduled brief | Free (Pro sections need Pro) |
| "Alert me when the macro regime changes" | A daily check that messages you when the regime flips | Pro |
| "Make me a Delphi macro regime widget" | A Home Screen widget for iPhone/iPad (iOS 26.4+) or Android | Pro |
| "How has Delphi's macro regime moved this year?" / "Show me the data behind Delphi's liquidity chart" | Score history and chart data from Delphi Markets | Pro |
| "What is Delphi's Allocation Index now?" | Delphi's model allocation and its published statistics, never a recommendation for you | Pro |

## Install

**Install from a computer first.** You can't add plugins from the Claude phone app. Install and connect Delphi once at claude.ai or in the desktop app, and it then works in the phone app too.

1. On your computer, in Claude (claude.ai or the desktop app), open **Customize → Plugins → Add → Add marketplace**.

   <img src="https://raw.githubusercontent.com/delphidigital/delphi-for-claude/main/docs/images/add-marketplace.png" alt="The Add button on Claude's Plugins page, opened to show Add marketplace at the bottom of the menu" width="260">

2. Paste `https://github.com/delphidigital/delphi-for-claude` as the URL and click **Sync**. Leave **Sync automatically** off: it needs the Claude GitHub App to have access to this repository, which only Delphi can grant. You'll get updates with **Check for updates** instead (see [Getting updates](#getting-updates)).

3. Find **Delphi** and click **Install**.
4. **Connect your Delphi account.** Installing doesn't sign you in. Open the Delphi plugin's **Connectors** tab, click **Connect**, and sign in with the Delphi account you use on the website. If sign-in loops, remove the connector and add it again.
5. **On your phone,** open the Claude app and start a new chat. Delphi is ready to use there too.

**Already added Delphi as a connector?** If you followed [delphidigital.io/connect](https://delphidigital.io/connect) before and added Delphi under **Settings → Connectors**, remove that connector once the plugin is installed. The plugin brings its own Delphi connector; with both, Claude has every Delphi tool twice and asks you to sign in to each.

**In Claude Code**, install in one step (Claude Code 2.1.275 or later):

```
/plugin install delphi --marketplace delphidigital/delphi-for-claude
```

Then run `/mcp`, choose the Delphi server and sign in with your Delphi account. If you added Delphi before with `claude mcp add`, remove that one with `claude mcp remove delphi`.

## Widgets

| Name | What it shows | Plan | Ask Claude |
|---|---|---|---|
| Macro Regime | Delphi's market regime (risk-on/risk-off) with its 0–100 score, plus the Liquidity, Policy, Growth, Inflation and Positioning scores | Pro | "Make me a Delphi macro regime widget" |

<img src="https://raw.githubusercontent.com/delphidigital/delphi-for-claude/main/docs/images/widget-small.png" alt="Small Macro Regime widget: Risk-off, 13 out of 100, on a 0 to 100 track" width="150"> <img src="https://raw.githubusercontent.com/delphidigital/delphi-for-claude/main/docs/images/widget-medium.png" alt="Medium Macro Regime widget: Risk-off 13 out of 100, with Liquidity 32, Policy 37, Growth 45, Inflation 54 and Positioning 47" width="320"> <img src="https://raw.githubusercontent.com/delphidigital/delphi-for-claude/main/docs/images/widget-large.png" alt="Large Macro Regime widget: 13 out of 100, Risk-off, dated Dec 15, on a 0 to 100 scale, with bars for the five supporting gauges" width="300">

Small, medium and large. The widget shows the same live numbers as [delphidigital.io/markets](https://delphidigital.io/markets).

**Example: the Macro Regime widget on an iPhone**

1. Install the plugin from a computer first (see [Install](#install)). Then, in the Claude app on your phone, start a new chat and ask: **Make me a Delphi macro regime widget**. You can also ask on the web or desktop and then open that chat on your phone.
2. Claude asks to use your Delphi connector once to build the widget. Tap **Yes, go ahead**.

3. When it's ready, Claude shows a **Delphi Macro Regime** widget card. Tap **Allow** so the widget can refresh from your Delphi connection.

   <img src="https://raw.githubusercontent.com/delphidigital/delphi-for-claude/main/docs/images/widget-step-allow.png" alt="The Delphi Macro Regime widget card with This widget needs your permission and an Allow button" width="300">

4. Long-press an empty spot on your Home Screen → **Edit** → **Add Widget**. Search for **Claude**, tap it, swipe to the size you want, and tap **Add Widget**.
5. If the new widget doesn't show the regime yet, long-press it → **Edit Widget** → **Widget**, and choose **Delphi Macro Regime**.

**Change the size later:** long-press the widget and pick a size from the icons at the top of the menu. Larger sizes add the five supporting scores.

On Android, step 4 is instead: long-press the Home Screen → **Widgets** → **Claude**, then drag the widget onto your Home Screen.

The iPhone or iPad needs iOS 26.4 or later and the latest Claude app.

Widgets refresh on their own using your Delphi connection. If one stops updating, reconnect Delphi in the plugin's **Connectors** tab.

- **New widgets:** when we release one, update the plugin (see [Getting updates](#getting-updates)), then ask Claude for it by name.
- **Design updates:** widgets already on your phone don't change when the plugin updates. Ask Claude to rebuild one to get the latest design.
- **Alerts:** widgets can't send notifications. To be told when the regime flips, ask "Alert me when the macro regime changes".

## Getting updates

- **In Claude:** open **Customize → Plugins → Add → Manage marketplaces**. On **delphi-for-claude**, open the **⋯** menu and click **Check for updates**. Do this when we announce a new version, or any time you want the latest. The Delphi plugin's **Files** tab shows which version you have.

  <img src="https://raw.githubusercontent.com/delphidigital/delphi-for-claude/main/docs/images/manage-marketplaces.png" alt="The Add menu on Claude's Plugins page, with Manage marketplaces at the bottom" width="240"> <img src="https://raw.githubusercontent.com/delphidigital/delphi-for-claude/main/docs/images/check-for-updates.png" alt="The delphi-for-claude marketplace's menu, with Check for updates at the top" width="320">

  After an update, Claude may show a notice that the plugin's files changed. That's expected.
- **In Claude Code:** run `claude plugin update delphi@delphi-digital`, then `/reload-plugins` in any open session (or restart Claude Code).

See what changed in the [changelog](https://github.com/delphidigital/delphi-for-claude/blob/main/CHANGELOG.md).

## Plans

Free Delphi accounts get search, full research reports and the research catch-up. Delphi Pro adds Delphi Markets: the Macro Regime (and its widget and alert) and its history, the House View, the Watchlist, the chart library and the Allocation Index. See [delphidigital.io](https://delphidigital.io); for connector help, see [delphidigital.io/connect](https://delphidigital.io/connect).

## Not investment advice

Delphi research is for information only and is not personal financial, investment or trading advice.

## Privacy

The plugin connects Claude to your Delphi account. See Delphi's [privacy policy](https://delphidigital.io/privacy-policy).

---

Maintained by Delphi Digital. Developers: see [CONTRIBUTING.md](https://github.com/delphidigital/delphi-for-claude/blob/main/CONTRIBUTING.md).
