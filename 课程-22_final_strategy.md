# ETF 趋势轮动最终策略

> 第四部分 · 风险管理与最终策略 · `22_final_strategy.py` · 383 行

- 源码：<https://github.com/ailabx/agilab/blob/master/%E7%A8%8B%E5%BA%8F%E5%91%98%E7%9A%84%E9%87%8F%E5%8C%96%E5%AE%9E%E6%88%98%E8%AF%BE-%E4%B8%93%E6%A0%8F%E9%85%8D%E5%A5%97%E4%BB%A3%E7%A0%81/22_final_strategy.py>

## 脚本说明

```text
ETF 趋势轮动最终策略

核心规则：
1. 每日按 trend_score(25) 选 top-2
2. 单只入选标的 trend_score 必须 >= 0.05，否则剔除
3. 空仓部分用国债 ETF（511020.SH）替代，占满总仓位上限
4. 无跟踪止盈，仅保留初始止损（3 倍 ATR）
5. ATR 反推仓位，总仓位上限 80%，单票上限 30%
6. 组合回撤 >= 15% 熔断，20 日冷静，25% 渐进恢复

用法：
    python 22_final_strategy.py
```

## 运行

```bash
cd 程序员的量化实战课-专栏配套代码
python 22_final_strategy.py
```

依赖 CSV 数据位于 `程序员的量化实战课-专栏配套代码/data/`。

---
← 返回 [[程序员的量化实战课]]
