# 仓位结构分析

> 第四部分 · 风险管理与最终策略 · `16_position_analysis.py` · 424 行

- 源码：<https://github.com/ailabx/agilab/blob/master/%E7%A8%8B%E5%BA%8F%E5%91%98%E7%9A%84%E9%87%8F%E5%8C%96%E5%AE%9E%E6%88%98%E8%AF%BE-%E4%B8%93%E6%A0%8F%E9%85%8D%E5%A5%97%E4%BB%A3%E7%A0%81/16_position_analysis.py>

## 脚本说明

```text
ETF 趋势轮动 + 仓位风险管理：仓位结构分析

在 15_position_risk_management.py 基础上，额外记录并分析：
- 每日总仓位比例、现金比例
- 每日持仓数量
- 每只持仓的入场价、止损价、最高价跟踪
- 止损/止盈触发统计
- 仓位分布直方图 / 时间序列

用法：
    python 16_position_analysis.py --top-n=2 --period=25
```

## 运行

```bash
cd 程序员的量化实战课-专栏配套代码
python 16_position_analysis.py
```

依赖 CSV 数据位于 `程序员的量化实战课-专栏配套代码/data/`。

---
← 返回 [[程序员的量化实战课]]
