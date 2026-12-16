# AgiLab Wiki

AgiLab（Agi 实验室）——将前沿 AI 技术落地为真实生产力：量化投资 · 多智能体 · 科研自动化。

- GitHub：<https://github.com/ailabx/agilab>
- 官网：<http://www.ailabx.com/>
- **在线量化策略看板：<https://ailabx.github.io/agilab/quant/>**

## 从这里开始

| 入口 | 说明 |
|---|---|
| [[量化策略看板]] | 在线看板：8 个策略的指标、曲线、对比、口径约定 |
| [[程序员的量化实战课]] | 专栏配套代码总目录（44 课 + 3 个公共模块，每份代码一页） |
| [[平台架构]] | 仓库结构与模块地图 |
| [[配置说明]] | Tushare token / LLM key 配置位置（`~/.agilab/config.toml`） |

## 量化策略看板（8 个策略）

| 策略 | 年化 | 夏普 | 最大回撤 | 页面 |
|---|---|---|---|---|
| ETF趋势轮动RSRS v11_plus | 32.09% | 2.24 | -9.17% | [[看板策略-v11_plus]] |
| ETF趋势轮动RSRS v11 | 31.12% | 2.27 | -9.67% | [[看板策略-etf_rotation_v11]] |
| 申赎资金流CTA轮动 | 20.92% | 1.08 | -21.52% | [[看板策略-flow_cta_rotation]] |
| RRG条件拥挤轮动 | 20.87% | 1.21 | -19.53% | [[看板策略-rrg_conditional]] |
| 混合趋势轮动 demo | 11.55% | 0.68 | -22.66% | [[看板策略-mixed_rotation_demo]] |
| 进取档 | 9.61% | 1.07 | -11.08% | [[看板策略-aggressive]] |
| 平衡档 | 8.99% | 1.23 | -7.89% | [[看板策略-balanced]] |
| 稳健档 | 7.71% | 1.51 | -4.98% | [[看板策略-conservative]] |

> 数据每日由 GitHub Actions 自动更新；当前数据截至 2026-12-15。

## 平台模块

- [[平台-数据层]]：Tushare → Parquet/SQLite 数据湖
- [[平台-因子研究]]：表达式引擎 / Alpha101 / Alpha158 / LightGBM
- [[平台-回测引擎]]：事件驱动回测（DataProvider 注入）
- [[平台-策略工坊]]：因子驱动策略回测
- [[平台-因子挖掘]]：LLM 因子挖掘 + AlphaMiner 自进化
- [[平台-多智能体]]：Agno 多智能体个股评估
- [[平台-Web与桌面端]]：FastAPI + wxPython

## 专栏与课程

- **核心课程**：以交易为生：“第二曲线”实盘导向实战策略课（全站策略代码详解 ·「授人以渔」）
- 进行中：《程序员的量化实战课》—— [[程序员的量化实战课]]

## 联系方式

- 小鹅通课程二维码 / QQ 群：见 <https://ailabx.github.io/agilab/quant/about.html>
- QQ 交流群：AGI量化实验室7群（720978169）
- 邮箱：86820609@qq.com
