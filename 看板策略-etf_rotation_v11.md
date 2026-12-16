# ETF趋势轮动RSRS v11

> 在线看板：<https://ailabx.github.io/agilab/quant/strategy_etf_rotation_v11.html> · 配置：[`quant/strategies/etf_rotation_v11.toml`](https://github.com/ailabx/agilab/blob/master/quant/strategies/etf_rotation_v11.toml)

## 核心指标

回测区间 **2020-01-02 ~ 2026-12-15**（daily调仓 | daily_exit=False | daily_entry=False）

| 指标 | 数值 |
|---|---|
| 年化收益 | 31.12% |
| 累计收益 | 511.28% |
| 年化波动 | 13.74% |
| 夏普 | 2.27 |
| 最大回撤 | -9.67% |
| 调仓笔数 | 1154 |

## 逐年收益

| 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|
| 30.67% | 21.93% | 29.11% | 41.57% | 23.86% | 33.23% | 27.20% |

## 当前持仓

| 代码 | 名称 | 权重 |
|---|---|---|
| `511090.SH` | 鹏扬中债-30年期国债ETF | 25.02% |
| `515880.SH` | 国泰中证全指通信ETF | 23.36% |

## 策略说明（TOML 注释摘要）

```text
ETF 趋势轮动 + RSRS 右偏增强版 v11（TOML 声明式，引擎：engine.py）
迁移自 strategy_v11.py（2026-11-23 修正版：universe 过滤 + 有状态信号 + CAGR 口径）
信号因子与聚宽版（joinquant/etf_trend_rotation_rsrs_v11.py）/ labx 版完全同口径。
核心规则（引擎统一语义）：
- 标的池：12 只（宽基/QDII/商品/债券/行业 ETF）
- 信号语义（有状态，对齐 labx 原版）：
* 买入条件（roc(close,1) >= -0.05 且 rsrs_right > 0，满足其一即可）当日触发
→ 标的获得持仓资格并保持（ffill），直到卖出条件触发
* 卖出满足任一即离场：trend_score2 >= 5 或 trend_score2 <= 0 或 rsrs_right < 0
- 排序：cs_zscore(trend_score2(close,20))，取前 4 + buffer 1
- 权重：等权，单标的上限 25%
- 回测口径：T 收盘信号 T 收盘成交、零滑点、万 1 佣金、
权重偏差 < 5% 不调仓、年化收益 = CAGR
基准参照（2020-01 ~ 2026-11，CAGR 口径）：
labx 原版:    32.85% / 2.13 / -9%  / 1228 笔
本 TOML 版:   ~32.0% / 2.3  / -8.8% / 1228 笔（交易笔数与 labx 完全一致）
【2026-11-27 变更：剔除银行 ETF 512800】
做过拟合审计后删掉银行，保留通信。理由（全部为实测，见 .workbuddy/memory/2026-11-27.md）：
- 银行与核心池相关性仅 +0.07、波动 18.2% 池内最低，**叙事上最该有分散价值**，
但实测边际贡献只有 +0.27pp（10 组参数里 6/10 为正，范围 -0.89 ~ +1.47）。
- 加入银行后 MDD 从 -8.11% 恶化到 -8.91%，是纯粹的成本。
- 剔除后：CAGR 31.93% → 31.99%，夏普 2.29 → 2.33，MDD -8.91% → -8.69%，笔数 1229 → 1148。
```

## 相关页面

- [[量化策略看板]]
- 全部策略对比：<https://ailabx.github.io/agilab/quant/all.html>
