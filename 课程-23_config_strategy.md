# 配置化 ETF 策略基础版

> 第五部分 · 配置化策略 · `23_config_strategy.py` · 292 行

- 源码：<https://github.com/ailabx/agilab/blob/master/%E7%A8%8B%E5%BA%8F%E5%91%98%E7%9A%84%E9%87%8F%E5%8C%96%E5%AE%9E%E6%88%98%E8%AF%BE-%E4%B8%93%E6%A0%8F%E9%85%8D%E5%A5%97%E4%BB%A3%E7%A0%81/23_config_strategy.py>

## 脚本说明

```text
按给定配置实现 ETF 策略基础版

配置语义：
- 每日运行
- 按 cs_zscore(trend_score2(close,20)) 选 top4
- 等权，max_weight=0.25
- buy: roc(close,1) >= -0.05
- sell: trend_score2 >= 5 或 <= 0
```

## 运行

```bash
cd 程序员的量化实战课-专栏配套代码
python 23_config_strategy.py
```

依赖 CSV 数据位于 `程序员的量化实战课-专栏配套代码/data/`。

---
← 返回 [[程序员的量化实战课]]
