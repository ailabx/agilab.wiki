# 通用回测引擎 backtest()

> 公共模块 · `engine.py` · 65 行

- 源码：<https://github.com/ailabx/agilab/blob/master/%E7%A8%8B%E5%BA%8F%E5%91%98%E7%9A%84%E9%87%8F%E5%8C%96%E5%AE%9E%E6%88%98%E8%AF%BE-%E4%B8%93%E6%A0%8F%E9%85%8D%E5%A5%97%E4%BB%A3%E7%A0%81/engine.py>

## 脚本说明

```text
通用回测引擎：接收价格矩阵和每日目标权重矩阵，执行调仓并返回净值、权重。

价格矩阵 prices: DataFrame, index=date, columns=assets
目标权重矩阵 weights_target: DataFrame, index=date, columns=assets, 每行之和 <= 1
空仓用权重 0 表示。
```

## 运行

```bash
cd 程序员的量化实战课-专栏配套代码
python engine.py
```

依赖 CSV 数据位于 `程序员的量化实战课-专栏配套代码/data/`。

---
← 返回 [[程序员的量化实战课]]
