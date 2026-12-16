# 趋势评分轮动（年化×R²）

> 第三部分 · 轮动策略进阶 · `09_trend_score_rotation.py` · 213 行

- 源码：<https://github.com/ailabx/agilab/blob/master/%E7%A8%8B%E5%BA%8F%E5%91%98%E7%9A%84%E9%87%8F%E5%8C%96%E5%AE%9E%E6%88%98%E8%AF%BE-%E4%B8%93%E6%A0%8F%E9%85%8D%E5%A5%97%E4%BB%A3%E7%A0%81/09_trend_score_rotation.py>

## 脚本说明

```text
趋势评分轮动策略：纳指100 / 红利低波 / 创业板 / 黄金

趋势评分 = 年化收益率 × R平方（对收盘价取 log 后做滚动加权线性回归）：
- 斜率 slope：对数价格的回归斜率，年化收益率 = exp(slope * 250) - 1；
- R平方：拟合优度，衡量趋势的"稳定程度"，clip 到 [0, 1]；
- 综合评分 = annualized_return × r_squared。

两个版本：
- trend_score  ：等权回归（近期与远期权重相同）；
- trend_score2 ：加权回归（权重线性递增 1→2，再平方，近期权重更高，与"五福"口径一致）。

轮动规则：
- 每天取评分最高的标的满仓（权重 1.0）；
- 若所有标的评分 <= 0，则空仓；
- 只在目标权重变化的日子调仓，避免重复扣费。

对照基准：ROC(20) 轮动（与 08_quad_rotation.py 的 ROC 版本一致）。

数据：Tushare 场外基金复权净值（已落盘到 data/）
  270042.OF  广发纳斯达克100ETF联接(QDII)-A -> 纳指100
  007466.OF  华泰柏瑞中证红利低波动ETF联接-A -> 红利低波
  110026.OF  易方达创业板ETF联接-A          -> 创业板
  000218.OF  国泰黄金ETF联接-A              -> 黄金
```

## 运行

```bash
cd 程序员的量化实战课-专栏配套代码
python 09_trend_score_rotation.py
```

依赖 CSV 数据位于 `程序员的量化实战课-专栏配套代码/data/`。

---
← 返回 [[程序员的量化实战课]]
