# 组合层面市场择时过滤

> 第四部分 · 风险管理与最终策略 · `20_market_filter.py` · 380 行

- 源码：<https://github.com/ailabx/agilab/blob/master/%E7%A8%8B%E5%BA%8F%E5%91%98%E7%9A%84%E9%87%8F%E5%8C%96%E5%AE%9E%E6%88%98%E8%AF%BE-%E4%B8%93%E6%A0%8F%E9%85%8D%E5%A5%97%E4%BB%A3%E7%A0%81/20_market_filter.py>

## 脚本说明

```text
ETF 趋势轮动：组合层面市场择时过滤
- 当被选中的 top_n 标的，trend_score <= 0 的单独剔除，不买入
- 空仓部分买入国债 ETF（511020.SH.csv) 替代

用法：
    python 20_market_filter.py --top-n=2 --period=25
```

## 运行

```bash
cd 程序员的量化实战课-专栏配套代码
python 20_market_filter.py
```

依赖 CSV 数据位于 `程序员的量化实战课-专栏配套代码/data/`。

---
← 返回 [[程序员的量化实战课]]
