# 混合趋势轮动 demo

> 在线看板：<https://ailabx.github.io/agilab/quant/strategy_mixed_rotation_demo.html> · 配置：[`quant/strategies/mixed_rotation_demo.toml`](https://github.com/ailabx/agilab/blob/master/quant/strategies/mixed_rotation_demo.toml)

## 核心指标

回测区间 **2020-01-02 ~ 2026-12-15**（weekly调仓 | daily_exit=False | daily_entry=False）

| 指标 | 数值 |
|---|---|
| 年化收益 | 11.55% |
| 累计收益 | 108.09% |
| 年化波动 | 17.03% |
| 夏普 | 0.68 |
| 最大回撤 | -22.66% |
| 调仓笔数 | 269 |

## 逐年收益

| 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|
| 13.16% | 10.98% | 4.94% | 16.11% | 9.16% | 21.58% | 2.47% |

## 当前持仓

| 代码 | 名称 | 权重 |
|---|---|---|
| `513500.SH` | 博时标普500ETF(QDII) | 50.00% |

## 策略说明（TOML 注释摘要）

```text
场外基金 + 场内 ETF 混合趋势轮动（演示混合池能力）
引擎按 data/<symbol>.csv 后缀自动识别：
.OF（场外净值，无 high/low）与 .SH/.SZ（场内日线）可同池回测。
注意：池内含场外基金时不能用 rsrs_right / rsrs_beta（无高低价会报错），
趋势类因子（trend_score2 / ma / roc / cs_zscore）全部可用。
信号（有状态，与 v11 同语义）：
买入（满足其一即可）：roc(close,1) >= -0.05 且 20 日趋势 > 0
卖出（满足任一）：20 日趋势 <= 0 或 close 跌破 MA20
排序：cs_zscore(trend_score2(close,20))，top2 + buffer 1
```

## 相关页面

- [[量化策略看板]]
- 全部策略对比：<https://ailabx.github.io/agilab/quant/all.html>
