# 按 JSON 配置实现 ETF 趋势轮动

> 公共模块 · `engine_from_json.py` · 439 行

- 源码：<https://github.com/ailabx/agilab/blob/master/%E7%A8%8B%E5%BA%8F%E5%91%98%E7%9A%84%E9%87%8F%E5%8C%96%E5%AE%9E%E6%88%98%E8%AF%BE-%E4%B8%93%E6%A0%8F%E9%85%8D%E5%A5%97%E4%BB%A3%E7%A0%81/engine_from_json.py>

## 脚本说明

```text
按用户 JSON 配置，从头实现 ETF 趋势轮动策略：
- RunDaily
- buy_rules: roc(close,1) >= -0.05
- sell_rules: trend_score2(close,20) >= 5 或 <= 0
- order_by: cs_zscore(trend_score2(close,20))
- order_by_topk=4, buffer=1, strict=True
- WeightEqually(max_weight=0.25), 即 round(0.98/n, 3) 且单只不超过 0.25
- Rebalance 5% 阈值 + 整数股
```

## 运行

```bash
cd 程序员的量化实战课-专栏配套代码
python engine_from_json.py
```

依赖 CSV 数据位于 `程序员的量化实战课-专栏配套代码/data/`。

---
← 返回 [[程序员的量化实战课]]
