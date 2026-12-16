# 优化二：ATR 止损 + 国债替代

> 第五部分 · 配置化策略 · `25_config_strategy_step2.py` · 315 行

- 源码：<https://github.com/ailabx/agilab/blob/master/%E7%A8%8B%E5%BA%8F%E5%91%98%E7%9A%84%E9%87%8F%E5%8C%96%E5%AE%9E%E6%88%98%E8%AF%BE-%E4%B8%93%E6%A0%8F%E9%85%8D%E5%A5%97%E4%BB%A3%E7%A0%81/25_config_strategy_step2.py>

## 脚本说明

```text
配置化 ETF 策略：优化二 —— ATR 初始止损 + 国债替代空仓

用法：
    python 25_config_strategy_step2.py --top-k=4 --period=20 --max-weight=0.25 --stop-atr=3.0 --score-threshold=0.05
```

## 运行

```bash
cd 程序员的量化实战课-专栏配套代码
python 25_config_strategy_step2.py
```

依赖 CSV 数据位于 `程序员的量化实战课-专栏配套代码/data/`。

---
← 返回 [[程序员的量化实战课]]
