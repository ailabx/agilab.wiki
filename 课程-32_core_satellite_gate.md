# 三层架构：核心 + 卫星 + gate

> 第六部分 · 引擎对照与大池扩展 · `32_core_satellite_gate.py` · 379 行

- 源码：<https://github.com/ailabx/agilab/blob/master/%E7%A8%8B%E5%BA%8F%E5%91%98%E7%9A%84%E9%87%8F%E5%8C%96%E5%AE%9E%E6%88%98%E8%AF%BE-%E4%B8%93%E6%A0%8F%E9%85%8D%E5%A5%97%E4%BB%A3%E7%A0%81/32_core_satellite_gate.py>

## 脚本说明

```text
32_core_satellite_gate.py — 三层架构：跨资产核心 + 行业卫星 + 全局 gate

31 课的教训：行业池单独跑 (-4.8%) 输在 2022 熊市满仓挨打——
纯行业池没有避险资产，trend_score 的截面排序在系统性下跌里选不出正收益标的。

本课的三层架构：
  ┌─ 核心层（60% 资金）：旧池 15 只跨资产（股票宽基+海外+商品+红利）
  │    → 2022 年有豆粕+64%/原油+36%/红利+7% 对冲，任何年份都有正趋势资产
  ├─ 卫星层（40% 资金）：280 只行业池按 trend_score 精选 top2
  │    → 吃行业轮动宽度（行业景气弹性）
  └─ gate 层（全局）：核心池 20 日动量中位数 ≤0 → 总仓位减半
       → 2022 型系统性熊市的第二道防线（仅核心层生效，保留对冲资产仓位）

执行模型（诚实口径）：
  - T 日信号 → T+1 收盘成交
  - 单边费率 fee（默认万 5）
  - 卫星层动态入池（上市满 60 日）
  - 尾部数据对齐截断

用法:
    python 32_core_satellite_gate.py
    python 32_core_satellite_gate.py --fee 0.0005 --core-w 0.6 --sat-k 2
```

## 运行

```bash
cd 程序员的量化实战课-专栏配套代码
python 32_core_satellite_gate.py
```

依赖 CSV 数据位于 `程序员的量化实战课-专栏配套代码/data/`。

---
← 返回 [[程序员的量化实战课]]
