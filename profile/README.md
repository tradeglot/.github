<div align="center">

# TradeGlot

**One place to connect your trading accounts, your code and your AI tools, built on the Glot trading language.**

Your money and your trades stay at the exchange or broker you choose. TradeGlot connects to them, checks every AI action against the limits you set, and gives you Glot: one deterministic, AI-friendly language for indicators, strategies and automated trading programs, with converters from Pine Script and MQL.

[Website](https://tradeglot.com) · [Docs](https://tradeglot.com/docs/) · [Glot Studio (Beta)](https://studio-preview.tradeglot.com/) · [Android app](https://tradeglot.com/#app) · [Library](https://tradeglot.com/library/) · [Language reference](https://tradeglot.com/docs/reference/) · [SDKs](https://github.com/tradeglot/glot-sdk) · [Standards](https://github.com/tradeglot/tgs)

</div>

> **Status: the Glot language is at 1.0; the products around it are in beta.** The language, the engine protocol, the report and candle formats and four TradeGlot Standards are stable: 1.x versions only add. Glot Studio, the Android app, the MCP server and the SDKs are open to try and still change. Trading in the apps runs on paper; real-money trading is not switched on.

## What's new (December 2026)

- **Glot 1.0:** the [language specification](https://github.com/tradeglot/glot-spec), the [engine protocol](https://github.com/tradeglot/glot-engine-protocol), the [candle format](https://github.com/tradeglot/glot-candle-format) and standards [TGS-1, 3, 8 and 13](https://github.com/tradeglot/tgs) are at 1.0, and the [report format](https://github.com/tradeglot/glot-report-schema) is at 1.1.
- **SDKs for TypeScript, Python and Go:** [version 0.1.0](https://github.com/tradeglot/glot-sdk) is on npm, PyPI and as a Go module.
- **Glot Studio is open source:** the [Studio shell](https://github.com/tradeglot/glot-studio) is public under Apache 2.0. The engine stays closed.
- **TradeGlot for Android:** live prices, a paper account, price alerts and an assistant you can type or talk to. [Download the APK](https://tradeglot.com/#app).
- **TradeGlot Lens for Chrome:** a side panel with Glot indicators, position size and alerts beside the chart you already use. [Test version](https://tradeglot.com/lens/), not in the Chrome Web Store yet.
- **Library:** [63 example scripts and short trading guides](https://tradeglot.com/library/), with pages in five languages.

## How it fits together

| Layer | What it is | Where it lives |
| --- | --- | --- |
| **Glot language** (tool layer) | Language spec, compiler and engine, Glot Studio, Pine Script and MQL converters, honest backtests | Open spec, formats, standards and Studio shell here; the engine and converters are closed |
| **TradeGlot platform** | Web and phone apps, TradeGlot ID sign-in, the MCP hub, the risk gate that checks every AI action, journal and assistant | Hosted by TradeGlot |
| **Partners** | Exchanges and brokers that hold money and fill orders, AI and data providers, copy-trading platforms | At each partner, connected through the [partner standard (TGS-6, draft)](https://github.com/tradeglot/tgs/tree/main/standards/tgs-06-api) |

## Try it today

- **Glot Studio (Beta):** paste Pine Script v4 to v6, MQL5 or MQL4, convert it, edit it with AI and backtest it in the browser. Export back to Pine Script or MQL comes with a report of what did not carry over. Open it at [studio-preview.tradeglot.com](https://studio-preview.tradeglot.com/).
- **Glot tools in your AI app:** connect Claude, ChatGPT, Cursor or another MCP client to `https://mcp.tradeglot.com/mcp` (sign in with TradeGlot ID) to check, convert and test Glot code. Setup: [mcp-hub](https://github.com/tradeglot/mcp-hub).
- **Your own code:** `npm install @tradeglotnpm/sdk`, `pip install tradeglot` or `go get github.com/tradeglot/glot-sdk/go`. The Glot code tools need no account. [Guide](https://tradeglot.com/docs/partners/use-the-tradeglot-sdk/).
- **On your phone:** [TradeGlot for Android](https://tradeglot.com/#app) (Android 7.0 or later, APK from our site, not on Google Play yet).
- **Charts:** `npm install @tradeglotnpm/charts` for the [Glot Charts](https://github.com/tradeglot/glot-charts) web library (preview).

## Why the Glot language

- **Same numbers everywhere.** Deterministic on server, browser, desktop and phone; every run carries a contract that replays it exactly.
- **Hard to write wrong.** No look-ahead in strategies, unit-typed prices, distances and money, fixed-point order math.
- **One strategy, every broker.** Risk-based position size and distance-based stop loss and take profit.
- **Easy for people and AI.** Few keywords, explicit types, and an error code with a suggested fix for every error.
- **Honest backtests.** In-sample and out-of-sample results always travel together, trials are counted and costs are stated.
- **Comes from code you already have.** Converters from Pine Script v4 to v6, MQL5 and MQL4.

```glot
glot 1.0

indicator "Double EMA" (overlay = true)

input fast = 12 (title = "Fast EMA", min = 1)
input slow = 26 (title = "Slow EMA", min = 1)

plot(ta.ema(close, fast), "Fast")
plot(ta.ema(close, slow), "Slow")
```

## Open repositories

| Area | Repository | What it is | Status |
| --- | --- | --- | --- |
| Language and standards | [glot-spec](https://github.com/tradeglot/glot-spec) | The language specification, grammar, standard library and conversion tables | **1.0** |
| | [tgs](https://github.com/tradeglot/tgs) | TradeGlot Standards (TGS): language, packages, data, partner API and events, AI access, signals, with conformance suites | **1.0**: TGS-1, 3, 8, 13; others draft or planned |
| Formats and protocols | [glot-engine-protocol](https://github.com/tradeglot/glot-engine-protocol) | JSON-RPC protocol between front ends and the Glot engine, TypeScript client | **1.0** |
| | [glot-report-schema](https://github.com/tradeglot/glot-report-schema) | Backtest report format (glot-report) and validator | **1.1** |
| | [glot-candle-format](https://github.com/tradeglot/glot-candle-format) | Market bars and ticks: Parquet, exact prices, hashed manifest, Python library | **1.0** |
| Building blocks | [glot-studio](https://github.com/tradeglot/glot-studio) | Glot Studio, the web IDE: editor, charts, backtests and AI. The engine is closed and not included | Beta |
| | [glot-sdk](https://github.com/tradeglot/glot-sdk) | TypeScript, Python and Go SDKs: code tools, reference prices, risk checks, read-only account data | Beta 0.1 |
| | [glot-charts](https://github.com/tradeglot/glot-charts) | Financial chart library for the web, on npm | Preview 0.2 |
| | [glot-extension-api](https://github.com/tradeglot/glot-extension-api) | Manifest, permissions and types for Glot Studio extensions | **1.0** |
| | [glot-extension-samples](https://github.com/tradeglot/glot-extension-samples) | Eight sample extensions covering every extension point and permission | **1.0** |
| AI and learning | [glot-mcp](https://github.com/tradeglot/glot-mcp) | MCP tools so AI assistants can check, convert, test and backtest Glot code | Hosted beta |
| | [mcp-hub](https://github.com/tradeglot/mcp-hub) | The hosted TradeGlot MCP server: setup, tools and boundary | Hosted beta |
| | [glot-skills](https://github.com/tradeglot/glot-skills) | Agent Skills that teach AI assistants to write Glot, size positions and check a strategy | In development |
| | [glot-examples](https://github.com/tradeglot/glot-examples) | 63 sample indicators, strategies and experts | In development |
| | [vscode-glot](https://github.com/tradeglot/vscode-glot) | VS Code extension: highlighting and language server | Preview |

**Where to start:** try [Glot Studio](https://studio-preview.tradeglot.com/), read the [docs](https://tradeglot.com/docs/) and the [language reference](https://tradeglot.com/docs/reference/), browse the [library](https://tradeglot.com/library/), then open an issue or a proposal on the repository it concerns. Partners start with [How a partner integrates](https://tradeglot.com/docs/partners/partner-integration-standard/).

## Rules we keep

- **AI acts only within the level you grant.** Per account you choose Read, Draft, Approve each order, or a signed mandate with hard limits ([access levels](https://tradeglot.com/docs/partners/ai-access-levels/)). TradeGlot checks every request outside the AI model; no level can withdraw or move money, and a language model is never in the tick-by-tick decision loop. Higher levels run on paper today; real money will be switched on country by country after legal review.
- **Not a broker.** TradeGlot is a technology provider: it holds no customer funds and matches no orders. Real orders go through a licensed broker or exchange, shown with its license on every order.
- **No copy trading inside TradeGlot.** Copy trading, paid signals and rankings stay at copy-trading partners.
- **Revenue never follows your trading.** No commissions per lot or per trade, no share of profit or loss.
- **No profit promises.** A backtest describes the past on the data it was given.

## Contribute

Issues and pull requests are welcome on every repository. Language changes start as issues and, when needed, RFCs in [glot-spec](https://github.com/tradeglot/glot-spec/tree/main/rfcs); standards changes start as proposals in [tgs](https://github.com/tradeglot/tgs/tree/main/proposals). Contributions need a signed Contributor License Agreement; each repository's `CONTRIBUTING.md` explains how.

Specifications are licensed under CC BY 4.0, code under Apache 2.0 or MIT; see each repository. "Glot" and "TradeGlot" are trademarks of TradeGlot. TradingView and Pine Script are trademarks of TradingView, Inc.; MetaTrader, MQL4 and MQL5 are trademarks of MetaQuotes Ltd.; TradeGlot is not affiliated with them.

<sub>Trading involves a high risk of losing money. Nothing here is investment advice, and past or simulated results do not guarantee future results.</sub>
