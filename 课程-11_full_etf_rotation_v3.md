# 全市场 ETF 轮动 v3（大类代表）

> 第三部分 · 轮动策略进阶 · `11_full_etf_rotation_v3.py` · 123 行

- 源码：<https://github.com/ailabx/agilab/blob/master/%E7%A8%8B%E5%BA%8F%E5%91%98%E7%9A%84%E9%87%8F%E5%8C%96%E5%AE%9E%E6%88%98%E8%AF%BE-%E4%B8%93%E6%A0%8F%E9%85%8D%E5%A5%97%E4%BB%A3%E7%A0%81/11_full_etf_rotation_v3.py>

## 脚本说明

```text
全市场 ETF 轮动策略 v3：大类代表 ETF 轮动

每个大类只选一只：
- A股成长：创业板
- A股价值：红利低波
- 跨境：纳指100
- 商品：黄金
- 债券：国债ETF

规则：
- 每天 ROC(60) 选最强，满仓；
- 若所有大类 ROC < 0，空仓；
- 只在目标权重变化日调仓。
```

## 运行

```bash
cd 程序员的量化实战课-专栏配套代码
python 11_full_etf_rotation_v3.py
```

依赖 CSV 数据位于 `程序员的量化实战课-专栏配套代码/data/`。

---
← 返回 [[程序员的量化实战课]]
