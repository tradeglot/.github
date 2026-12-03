<div align="center">

# TradeGlot

**One trading language for indicators, strategies and automated trading programs.**

The Glot language brings the bar-by-bar model of Pine Script and the event-driven model of MQL5 and MQL4 together in one deterministic, AI-friendly language, built in the open.

[Website](https://tradeglot.com) · [Language spec](https://github.com/tradeglot/glot-spec) · [Standards](https://github.com/tradeglot/tgs) · [Examples](https://github.com/tradeglot/glot-examples)

</div>

> **Status: in development.** The Glot language is at draft 0.3 and no implementation is publicly released yet. Everything in these repositories is a draft and may change before 1.0. We publish early so you can read, comment and propose changes.

## Why the Glot language

- **Same numbers everywhere.** Deterministic on server, browser, desktop and phone; every run carries a contract that replays it exactly.
- **Hard to write wrong.** No look-ahead in strategies, unit-typed prices, distances and money, fixed-point order math.
- **One strategy, every broker.** Risk-based position size and distance-based stop loss and take profit.
- **Easy for people and AI.** Few keywords, explicit types, and an error code with a suggested fix for every error.
- **Honest backtests.** In-sample and out-of-sample results always travel together, trials are counted and costs are stated.
- **Comes from code you already have.** Conversion tables from Pine Script v4 to v6, MQL5 and MQL4.

```glot
glot 0.3

indicator "Double EMA" (overlay = true)

input fast = 12 (title = "Fast EMA", min = 1)
input slow = 26 (title = "Slow EMA", min = 1)

plot(ta.ema(close, fast), "Fast")
plot(ta.ema(close, slow), "Slow")
```

## Open repositories

| Area | Repository | What it is | Status |
| --- | --- | --- | --- |
| Language and standards | [glot-spec](https://github.com/tradeglot/glot-spec) | The language specification, grammar, standard library and conversion tables | Draft 0.3 |
| | [tgs](https://github.com/tradeglot/tgs) | TradeGlot Standards (TGS): numbered standards with conformance suites | Drafts |
| Formats and protocols | [glot-engine-protocol](https://github.com/tradeglot/glot-engine-protocol) | JSON-RPC protocol between front ends and the Glot engine, TypeScript client | Draft 0.1 |
| | [glot-report-schema](https://github.com/tradeglot/glot-report-schema) | Backtest report format (glot-report) and validator | Draft 0.1 |
| | [glot-candle-format](https://github.com/tradeglot/glot-candle-format) | Market bars and ticks: Parquet, exact prices, hashed manifest, Python library | Draft 0.1 |
| Building blocks | [glot-charts](https://github.com/tradeglot/glot-charts) | Financial chart library for the web | Preview 0.1 |
| | [glot-extension-api](https://github.com/tradeglot/glot-extension-api) | Manifest, permissions and types for Glot Studio extensions | Draft 0.1 |
| | [glot-extension-samples](https://github.com/tradeglot/glot-extension-samples) | One sample extension per extension point | Draft |
| AI and learning | [glot-mcp](https://github.com/tradeglot/glot-mcp) | MCP server interface so AI assistants can check, convert and backtest Glot code | In development |
| | [glot-skills](https://github.com/tradeglot/glot-skills) | Agent Skills that teach AI assistants to write Glot | In development |
| | [glot-examples](https://github.com/tradeglot/glot-examples) | Sample indicators and strategies | In development |
| | [vscode-glot](https://github.com/tradeglot/vscode-glot) | VS Code extension: highlighting and language server | Planned |

**Where to start:** read the [language spec](https://github.com/tradeglot/glot-spec), browse the [examples](https://github.com/tradeglot/glot-examples), then open an issue or a proposal on the repository it concerns.

## What we will not build

- **No AI trading on its own.** AI tools can check, explain, convert and backtest code; they never place a real-money order, and a language model is never in the real-time decision loop.
- **Not a broker.** TradeGlot is a technology provider: it holds no customer funds, and real orders go through a licensed broker.
- **No profit promises.** A backtest describes the past on the data it was given.

## Contribute

Issues and pull requests are welcome on every repository. Language changes start as issues and, when needed, RFCs in [glot-spec](https://github.com/tradeglot/glot-spec/tree/main/rfcs). Contributions need a signed Contributor License Agreement; each repository's `CONTRIBUTING.md` explains how.

Specifications are licensed under CC BY 4.0, code under Apache 2.0 or MIT; see each repository. "Glot" and "TradeGlot" are trademarks of TradeGlot. TradingView and Pine Script are trademarks of TradingView, Inc.; MetaTrader, MQL4 and MQL5 are trademarks of MetaQuotes Ltd.; TradeGlot is not affiliated with them.

<sub>Trading involves risk of loss. Nothing here is investment advice, and past or simulated results do not guarantee future results.</sub>
