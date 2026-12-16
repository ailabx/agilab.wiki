# ETF 轮动 + 仓位风险管理

> 第四部分 · 风险管理与最终策略 · `15_position_risk_management.py` · 324 行

- 源码：<https://github.com/ailabx/agilab/blob/master/%E7%A8%8B%E5%BA%8F%E5%91%98%E7%9A%84%E9%87%8F%E5%8C%96%E5%AE%9E%E6%88%98%E8%AF%BE-%E4%B8%93%E6%A0%8F%E9%85%8D%E5%A5%97%E4%BB%A3%E7%A0%81/15_position_risk_management.py>

## 脚本说明

```text
ETF 趋势轮动 + 仓位风险管理

核心规则：
1. 调仓日按 trend_score 选 top-N，按 ATR 反推仓位，再归一化到总仓位上限。
2. 持仓期间每日检查 ATR 止损 + 跟踪止盈，触发则离场转现金。
3. 组合净值从高点回撤 >= 6% 时熔断，暂停开新仓；熔断解除后按 50% -> 75% -> 100% 渐进恢复。

用法：
    python 15_position_risk_management.py --top-n=2 --period=25 --fuse-dd=0.06
```

## 运行

```bash
cd 程序员的量化实战课-专栏配套代码
python 15_position_risk_management.py
```

依赖 CSV 数据位于 `程序员的量化实战课-专栏配套代码/data/`。

---
← 返回 [[程序员的量化实战课]]
