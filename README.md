<!-- LIANGSHUYUAN:BADGE:START -->
<div align="center">

[![量枢院](https://img.shields.io/static/v1?label=%E9%87%8F%E6%9E%A2%E9%99%A2&message=Quant+Pivot+Academy&color=0f172a&style=for-the-badge)](https://lsy.quant789.com/)
[![期次](https://img.shields.io/static/v1?label=%E6%9C%9F%E6%AC%A1&message=%E9%87%8F%E6%9E%A2%E9%99%A2%E4%BA%8C%E6%9C%9F&color=0e6ba8&style=for-the-badge)](https://github.com/quantskills/LiangShuYuan)
[![成员](https://img.shields.io/static/v1?label=%E9%87%8F%E6%9E%A2%E9%99%A2%E6%88%90%E5%91%98&message=%E7%8E%8B%E5%93%B2&color=d97706&style=for-the-badge)](https://lsy.quant789.com/honors)

**🏛️ 量枢院（Quant Pivot Academy）共创成果** · **量枢院二期（2026年7月）** · 编号 `JUL-30` · 作者：**王哲**

量枢院是 PandaAI 生态中的 AI 量化研究共建社区 · [🏛️ 量枢院官网](https://lsy.quant789.com/) · [🏆 公开荣誉榜](https://lsy.quant789.com/honors) · [📚 全部往期成果](https://github.com/quantskills/LiangShuYuan) · [🌐 三平台策略展厅](https://quantskills.github.io/LiangShuYuan/)

</div>

---
<!-- LIANGSHUYUAN:BADGE:END -->

简体中文 | [English](README.en.md)

# ETF 折溢价套利扫描

> 量枢院共创成果（编号：`JUL-30` · 作者：**王哲**）。

## 入口与说明

- [`SKILL.md`](./SKILL.md)
- [`etf-premium-scan/SKILL.md`](./etf-premium-scan/SKILL.md)

## 免责声明

仅用于量化研究与方法验证，不构成任何投资建议。

## 风险边界、社区声明与开源协议

- **数据来源**：PandaData fund/ETF PCF baskets, constituent daily prices (`get_stock_daily`), and ETF secondary-market prices; pre-built sample stored in `etf-premium-scan-output/`.
- **核心假设**：Stock-ETF constituent prices approximate creation/redemption basket value; bond, gold, and cross-border ETFs require additional underlying valuation feeds.
- **关键参数**：Z-score lookback windows, minimum liquidity thresholds, impact cost coefficients, and cash-substitution risk caps in `etf-premium-scan/scripts/`.
- **适用限制**：Daily/snapshot IOPV estimates cannot capture intraday auction latency, creation/redemption quota caps, or cross-market FX/holiday settlement lags.
- **风险边界**：Wide ETF premiums/discounts often reflect genuine subscription limits, FX quotas, or illiquid constituents rather than riskless arbitrage; for research use only.
- **非投资建议声明**：本仓库内容仅用于量化研究与教育学习，**不构成任何投资建议**、交易要约或收益承诺；历史回测与样本研究不代表未来表现。
- **社区项目状态**：本项目由量枢院（PandaAI 生态下的 AI 量化研究共创社区，非 QuantSkills 下属机构）成员 **王哲** 共创贡献，属于 QuantSkills 社区项目（Community Project），未宣称获得 QuantSkills 官方认证或背书。
- **开源协议**：本项目采用 [GNU GPL-3.0-only](LICENSE) 开源协议。
