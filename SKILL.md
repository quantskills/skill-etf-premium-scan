---
name: skill-etf-premium-scan
description: Scan A-share ETF premium/discount spreads, self-computed IOPV, cash-substitution/suspension risks, impact costs, and historical z-scores, or query pre-exported Parquet outputs. Use when evaluating ETF premium/discount arbitrageability.
quantSkills:
  schema_version: "2.0.0"
  organization: quantskills
  organization_url: https://github.com/quantskills
  repository: skill-etf-premium-scan
  repository_url: https://github.com/quantskills/skill-etf-premium-scan
  project_type: skill
  license: GPL-3.0-only
  maintainer: LiangShuYuan / 王哲
  catalog:
    category: "03"
    subcategory: 03.etf-fund-index
  workflow:
    primary_stage: factor-screening
    workflow_stages:
    - data-ingestion
    - factor-screening
    - backtesting
    - monitoring
  tags:
  - etf
  - iopv
  - premium-discount
  - arbitrage
  - a-share
  requires: []
  summary_zh: 计算并扫描 A 股 ETF 折溢价、自算 IOPV、现金替代/停牌与冲击成本，并提供预生成结果查询。
  summary_en: Scans A-share ETF premiums/discounts, self-computed IOPV, suspension/cash-substitution risks, and historical z-scores with Parquet outputs.
  status: active
  validation_level: listed
  maintainer_type: community
  platforms:
  - cursor
  - claude-code
  - codex
  - hermes
  - openclaw
  interface:
    mode: natural-language
---

# ETF 折溢价扫描生产结果样本

## 结果文件
- 主结果样本：`etf-premium-scan-output/etf_premium_scan.parquet`（相对本 `SKILL.md` 所在目录）
- 样本说明：`etf-premium-scan-output/README.md`
- 完整成分风险与分日 parts 未随轻量包内置，需从外部生产存储读取或用开发 skill 重新生成。
- 完整生产更新频率：每日收盘后
- 生成方式：由开发 skill `etf-premium-scan` 的 `etf-premium-scan/scripts/export_production.py` 生成

## 主结果字段
| 字段 | 说明 |
|---|---|
| `trade_date` | 交易日期 |
| `fund_code` | ETF 代码 |
| `iopv` | 自算单份 ETF 理论价值 |
| `iopv_source` | IOPV 来源；非 `self_calculated_basket` 时不得直接交易 |
| `cr_implied_iopv` | 申赎清单金额隐含的单份 IOPV |
| `iopv_rel_diff` | 自算 IOPV 与申赎清单隐含 IOPV 的相对偏离 |
| `iopv_reconciliation_status` | `pass` / `failed` / `no_reference` / `not_self_calculated` |
| `adjusted_cash_component` | 用于 IOPV 计算的现金差额；必要时扣除已在现金替代中计入的金额 |
| `cash_component_overlap_risk` | 现金差额与现金替代金额可能重叠 |
| `premium_bp` | 裸折溢价，bp |
| `premium_zscore` | 历史折溢价 z-score |
| `premium_history_source` | z-score 历史折溢价来源 |
| `cash_substitution_ratio` | 现金替代比例 |
| `impact_cost_bp` | 冲击成本 |
| `net_edge_bp` | 扣成本后的净边际 |
| `quota_status` | 申购/赎回方向额度状态 |
| `tradable` | 是否通过硬性可交易门槛 |
| `risk_level` | 风险等级 |
| `direction` | 套利方向 |
| `signal` | `arbitrage` / `watch` / `blocked` |
| `block_reason` | 阻断原因 |

## 读取规则
```python
import pandas as pd
from pathlib import Path

skill_root = Path("ETF")  # 若当前目录已经是 ETF，可改为 Path(".")
df = pd.read_parquet(skill_root / "etf-premium-scan-output" / "etf_premium_scan.parquet")
latest = df["trade_date"].max()
signals = df[(df["trade_date"] == latest) & (df["signal"] == "arbitrage")]
```

## 轻量包验收
```bash
cd ETF/etf-premium-scan
python scripts/validate_light_package.py
```

该验收只读取 `ETF/SKILL.md` 和 `ETF/etf-premium-scan-output/etf_premium_scan.parquet`，用于确认相对路径、字段契约、主键、IOPV 复核阻断、现金项重叠阻断和 z-score 门槛，不拉取接口、不重新计算 IOPV。

## 禁止行为
- 不允许在 agent 调用时重新拉取 `panda_data` 原始接口。
- 不允许在 agent 调用时重新计算 IOPV。
- 不允许忽略 `block_reason` 直接按裸 `premium_bp` 排序交易。
- 不允许忽略 `iopv_reconciliation_status == "failed"` 的结果。
- 不允许忽略 `cash_component_overlap_risk` 直接交易。
- 不允许把跨境 ETF 与境内 ETF 用同一裸折溢价阈值比较。

## 关联资源
- 开发 skill：[`etf-premium-scan`](etf-premium-scan/SKILL.md)
- 数据口径：[`etf-premium-scan/references/data_guide.md`](etf-premium-scan/references/data_guide.md)

## 风险边界、社区声明与开源协议

- **数据来源**：PandaData fund/ETF PCF baskets, constituent daily prices (`get_stock_daily`), and ETF secondary-market prices; pre-built sample stored in `etf-premium-scan-output/`.
- **核心假设**：Stock-ETF constituent prices approximate creation/redemption basket value; bond, gold, and cross-border ETFs require additional underlying valuation feeds.
- **关键参数**：Z-score lookback windows, minimum liquidity thresholds, impact cost coefficients, and cash-substitution risk caps in `etf-premium-scan/scripts/`.
- **适用限制**：Daily/snapshot IOPV estimates cannot capture intraday auction latency, creation/redemption quota caps, or cross-market FX/holiday settlement lags.
- **风险边界**：Wide ETF premiums/discounts often reflect genuine subscription limits, FX quotas, or illiquid constituents rather than riskless arbitrage; for research use only.
- **非投资建议声明**：本仓库内容仅用于量化研究与教育学习，**不构成任何投资建议**、交易要约或收益承诺；历史回测与样本研究不代表未来表现。
- **社区项目状态**：本项目由量枢院（PandaAI 生态下的 AI 量化研究共创社区，非 QuantSkills 下属机构）成员 **王哲** 共创贡献，属于 QuantSkills 社区项目（Community Project），未宣称获得 QuantSkills 官方认证或背书。
- **开源协议**：本项目采用 [GNU GPL-3.0-only](LICENSE) 开源协议。
