# 趋势评分轮动（vbt 版）

> 第三部分 · 轮动策略进阶 · `09_trend_score_rotation_vbt.py` · 143 行

- 源码：<https://github.com/ailabx/agilab/blob/master/%E7%A8%8B%E5%BA%8F%E5%91%98%E7%9A%84%E9%87%8F%E5%8C%96%E5%AE%9E%E6%88%98%E8%AF%BE-%E4%B8%93%E6%A0%8F%E9%85%8D%E5%A5%97%E4%BB%A3%E7%A0%81/09_trend_score_rotation_vbt.py>

## 脚本说明

```text
趋势评分轮动策略（vectorbt from_orders 版）：纳指100 / 红利低波 / 创业板 / 黄金

与 09_trend_score_rotation.py 对应，使用 vectorbt 的 from_orders + targetpercent 实现，
用于和自研 engine 做对照。

规则：
- 趋势评分 = 年化收益率 × R平方（对收盘价取 log 后做滚动加权线性回归）；
- 每天取评分最高的标的满仓（权重 1.0）；
- 若所有标的评分 <= 0，则空仓（权重 0）。
```

## 运行

```bash
cd 程序员的量化实战课-专栏配套代码
python 09_trend_score_rotation_vbt.py
```

依赖 CSV 数据位于 `程序员的量化实战课-专栏配套代码/data/`。

---
← 返回 [[程序员的量化实战课]]
