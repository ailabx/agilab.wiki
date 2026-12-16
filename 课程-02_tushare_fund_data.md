# 用 Tushare 拉场外基金净值

> 第一部分 · 数据准备 · `02_tushare_fund_data.py` · 205 行

- 源码：<https://github.com/ailabx/agilab/blob/master/%E7%A8%8B%E5%BA%8F%E5%91%98%E7%9A%84%E9%87%8F%E5%8C%96%E5%AE%9E%E6%88%98%E8%AF%BE-%E4%B8%93%E6%A0%8F%E9%85%8D%E5%A5%97%E4%BB%A3%E7%A0%81/02_tushare_fund_data.py>

## 脚本说明

```text
使用 Tushare 拉取场外基金历史净值（复权），并保存为 CSV。

用法示例:
    python 02_tushare_fund_data.py --symbols='050002.OF,270042.OF,110026.OF,000218.OF'
    python 02_tushare_fund_data.py --symbols='000001,000003,519915' --outdir=E:/agilab/data

输出文件:
    <outdir>/<symbol>.csv  (字段: date, close)
```

## 运行

```bash
cd 程序员的量化实战课-专栏配套代码
python 02_tushare_fund_data.py
```

依赖 CSV 数据位于 `程序员的量化实战课-专栏配套代码/data/`。

---
← 返回 [[程序员的量化实战课]]
