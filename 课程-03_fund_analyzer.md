# 基金业绩分析：指标 + 对比图

> 第一部分 · 数据准备 · `03_fund_analyzer.py` · 339 行

- 源码：<https://github.com/ailabx/agilab/blob/master/%E7%A8%8B%E5%BA%8F%E5%91%98%E7%9A%84%E9%87%8F%E5%8C%96%E5%AE%9E%E6%88%98%E8%AF%BE-%E4%B8%93%E6%A0%8F%E9%85%8D%E5%A5%97%E4%BB%A3%E7%A0%81/03_fund_analyzer.py>

## 脚本说明

```text
基金业绩分析脚本。

支持读取由 01/02 号脚本生成的 <symbol>.csv（字段：date, close），
计算年化收益、最大回撤、回撤区间、滚动收益、波动率、夏普、卡玛等指标，
并用 matplotlib 绘制归一化后的时间序列对比图。

用法示例:
    python 03_fund_analyzer.py --symbols='050002.OF,270042.OF,110026.OF,000218.OF' --data-dir=E:/agilab/data/tushare --outdir=E:/agilab/data
    python 03_fund_analyzer.py --symbols='E:/agilab/data/tushare/050002.OF.csv,E:/agilab/data/tushare/270042.OF.csv' --outdir=E:/agilab/data
```

## 运行

```bash
cd 程序员的量化实战课-专栏配套代码
python 03_fund_analyzer.py
```

依赖 CSV 数据位于 `程序员的量化实战课-专栏配套代码/data/`。

---
← 返回 [[程序员的量化实战课]]
