# ROC / Slope / 趋势评分三策略对比

> 第三部分 · 轮动策略进阶 · `10_compare_three_strategies.py` · 160 行

- 源码：<https://github.com/ailabx/agilab/blob/master/%E7%A8%8B%E5%BA%8F%E5%91%98%E7%9A%84%E9%87%8F%E5%8C%96%E5%AE%9E%E6%88%98%E8%AF%BE-%E4%B8%93%E6%A0%8F%E9%85%8D%E5%A5%97%E4%BB%A3%E7%A0%81/10_compare_three_strategies.py>

## 脚本说明

```text
把 ROC(20)、Slope(20)、趋势评分(加权) 三个策略的净值画在一张图里对比。

数据：
- ROC(20) 和 Slope(20) 来自 08_quad_rotation.py
- 趋势评分(加权) 来自 09_trend_score_rotation.py
```

## 运行

```bash
cd 程序员的量化实战课-专栏配套代码
python 10_compare_three_strategies.py
```

依赖 CSV 数据位于 `程序员的量化实战课-专栏配套代码/data/`。

---
← 返回 [[程序员的量化实战课]]
