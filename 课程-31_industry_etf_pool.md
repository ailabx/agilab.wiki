# 行业 ETF 池扩容 15 → 50 只

> 第六部分 · 引擎对照与大池扩展 · `31_industry_etf_pool.py` · 440 行

- 源码：<https://github.com/ailabx/agilab/blob/master/%E7%A8%8B%E5%BA%8F%E5%91%98%E7%9A%84%E9%87%8F%E5%8C%96%E5%AE%9E%E6%88%98%E8%AF%BE-%E4%B8%93%E6%A0%8F%E9%85%8D%E5%A5%97%E4%BB%A3%E7%A0%81/31_industry_etf_pool.py>

## 脚本说明

```text
31_industry_etf_pool.py — 行业 ETF 池扩容：15 只 → 50 只

数据源：alphalab data 模块的 ETF 全量库（~/.agilab/datalake/parquet/etf_bars/）
    - etf_bars: 2020-2026 全市场 ETF 日线（含复权因子）
    - etf_basic: ETF 基础信息（name/fund_type/list_date）

三步：
  1) 从本地数据选行业 ETF 池（关键词 + 流动性过滤，零下载）
  2) 构建 date × symbol 后复权 close 矩阵
  3) trend_score2 策略原样跑大池子（诚实口径：T 日信号 → T+1 收盘成交）

用法:
    python 31_industry_etf_pool.py --pool               # 步骤1：构建池清单
    python 31_industry_etf_pool.py --backtest           # 步骤2+3：大池诚实回测
    python 31_industry_etf_pool.py --backtest --fee 0.0005 --top-k 4
```

## 运行

```bash
cd 程序员的量化实战课-专栏配套代码
python 31_industry_etf_pool.py
```

依赖 CSV 数据位于 `程序员的量化实战课-专栏配套代码/data/`。

---
← 返回 [[程序员的量化实战课]]
