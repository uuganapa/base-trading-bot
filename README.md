# Base Trading Bot

Base Trading Bot is an offline-first, scriptable release for base trading bot workflows. It provides strategy execution, order routing, and backtesting hooks for local evaluation, with no network calls.

## Download

| OS | Package | Download |
| --- | --- | --- |
| Windows | zip | [Download](../../releases/latest/download/base-trading-win-x64.zip) |
| macOS | zip | [Download](../../releases/latest/download/base-trading-macos-universal.zip) |
| Linux | tar.gz | [Download](../../releases/latest/download/base-trading-linux-x86_64.tar.gz) |

Extract the archive for your platform and run the binary from the extracted folder.

Strategy files stay explicit so changes to parameters are easy to review. Reports preserve consistent field names across runs for straightforward comparison.

## Preview

<img src="assets/base-trading-windows-481da7.jpg" width="650" alt="base-trading workspace capture">

Every run is driven by explicit strategy and routing inputs, making it easy to compare decisions and replay results across configurations.

## Features

- Strategy execution engine with deterministic step logs.
- Order routing planner with configurable venue rules.
- Backtesting hooks for local candle datasets.
- Scriptable JSON output and offline-first operation.
- Review every planned action against current conditions before connecting a live adapter.
- Per-step logs capture decisions and timing details for later inspection.

## Getting Started

1. Download the archive for your platform and extract it.
2. Prepare strategy, routing, and market data files.
3. Run the local executor or a backtest with your configuration.
4. Review the trade log and routing summary in the output report.

Keep input files and output reports together so scenarios are easy to reproduce. Extract the archive and review sample strategy inputs before the first run.

Keep strategy inputs and generated reports together so each evaluation is easy to repeat.

## Screenshots

The gallery shows the remaining platform views and a sample result.

| Preview 1 | Preview 2 |
| --- | --- |
| <img src="assets/base-trading-linux-900be4.png" width="380" alt="base-trading terminal session"> | <img src="assets/base-trading-macos-463953.webp" width="380" alt="base-trading terminal session"> |
| <img src="assets/base-trading-view1-51115b.webp" width="380" alt="base-trading console log"> |  |

Local validation checks strategy fields, order limits, and required input files. Export reports as JSON when another script needs to consume the results.

## Limitations

The release simulates execution locally and never places live orders. Market data and routing rules must be supplied by the operator, and results do not guarantee future performance.

Released under the MIT license; see [LICENSE](LICENSE).

Strategy files stay explicit so changes to parameters are easy to review. Reports preserve consistent field names across runs for straightforward comparison.
