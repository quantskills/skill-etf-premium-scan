[简体中文](README.md) | English

> **LiangShuYuan (量枢院) Community Contribution** · Contributor: **王哲** · Program: Cohort 2 (Legacy 2026-02) (`JUL-30`)  
> [LiangShuYuan](https://lsy.quant789.com/) is an AI quantitative research co-creation community in the PandaAI ecosystem (independent of and not subordinate to QuantSkills). Full community showcase: [quantskills/LiangShuYuan](https://github.com/quantskills/LiangShuYuan).

# ETF Premium & Discount Arbitrage Scanner Skill

An ETF cross-sectional arbitrageability research toolkit combining a read-only output query layer (root `SKILL.md` & `etf-premium-scan-output/`) with a full build/scan pipeline (`etf-premium-scan/`). It computes ETF IOPV from PCF creation/redemption baskets and constituent prices, flags cash-substitution and suspension risks, estimates market impact, and ranks spreads via historical z-scores.

## Key Highlights

- Computes constituent-based IOPV, premium/discount spreads, and historical z-score thresholds (`etf-premium-scan/scripts/scan.py`).
- Explicitly models cash-substitution flags, suspended constituent exposure, and liquidity/impact penalties (`etf-premium-scan/references/formulas.md`).
- Includes backtest, validation, dashboard builder, and lightweight Parquet sample (`etf-premium-scan-output/etf_premium_scan.parquet`).

## Entrypoint & Repository Layout

- **Canonical Declaration**: [`SKILL.md`](SKILL.md)
- **Primary Chinese Documentation**: [`README.md`](README.md)

### Sub-module Entrypoints

- [`etf-premium-scan/SKILL.md`](etf-premium-scan/SKILL.md)

### Top-Level Files & Directories

- `etf-premium-scan-output/`
- `etf-premium-scan/`
- `.gitignore`
- `LICENSE`
- `README.en.md`
- `README.md`
- `SKILL.md`

## Multi-Runtime Compatibility

| Runtime | Entrypoint | Notes |
|---|---|---|
| Claude Code | `SKILL.md` | Load the root declaration and inspect local docs/scripts |
| Codex | `SKILL.md` | Use root declaration and scripts for reproducible execution |
| Cursor | `SKILL.md` | Reference root declaration alongside repository workflows |
| Hermes | `SKILL.md` | Portable root declaration with explicit risk boundaries |
| OpenClaw | `SKILL.md` | Invoked by declared catalog category and workflow stage |

## Quant Risk & Methodological Boundaries

- **Data Source**: PandaData fund/ETF PCF baskets, constituent daily prices (`get_stock_daily`), and ETF secondary-market prices; pre-built sample stored in `etf-premium-scan-output/`.
- **Assumptions**: Stock-ETF constituent prices approximate creation/redemption basket value; bond, gold, and cross-border ETFs require additional underlying valuation feeds.
- **Parameters**: Z-score lookback windows, minimum liquidity thresholds, impact cost coefficients, and cash-substitution risk caps in `etf-premium-scan/scripts/`.
- **Limitations**: Daily/snapshot IOPV estimates cannot capture intraday auction latency, creation/redemption quota caps, or cross-market FX/holiday settlement lags.
- **Risk Boundary**: Wide ETF premiums/discounts often reflect genuine subscription limits, FX quotas, or illiquid constituents rather than riskless arbitrage; for research use only.

## Community Project Status & Disclaimer

- **Research & Education Only**: This repository is published strictly for quantitative research and education. It **does not constitute investment advice**, a solicitation, or a guarantee of future returns.
- **Community Project**: This is an independent community contribution from LiangShuYuan member **王哲** to the QuantSkills catalog (`maintainer_type: community`, `validation_level: listed`). It does not claim official QuantSkills verification or endorsement.
- **Third-Party Data**: Any external data accessed via PandaData or public sources remains subject to the respective provider's terms of use.

## License

This repository is licensed under the [GNU General Public License v3.0 only (GPL-3.0-only)](LICENSE).
