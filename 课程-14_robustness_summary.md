# 稳健性测试汇总图

> 第三部分 · 轮动策略进阶 · `14_robustness_summary.py` · 195 行

- 源码：<https://github.com/ailabx/agilab/blob/master/%E7%A8%8B%E5%BA%8F%E5%91%98%E7%9A%84%E9%87%8F%E5%8C%96%E5%AE%9E%E6%88%98%E8%AF%BE-%E4%B8%93%E6%A0%8F%E9%85%8D%E5%A5%97%E4%BB%A3%E7%A0%81/14_robustness_summary.py>

## 脚本说明

```text
稳健性测试汇总图：
- 原始策略 (period=25, top_n=2)
- 滚动窗口 (window=252)
- 样本外 (2024-2026)
- 蒙特卡洛 5%/中位数/95% 净值区间
```

## 运行

```bash
cd 程序员的量化实战课-专栏配套代码
python 14_robustness_summary.py
```

依赖 CSV 数据位于 `程序员的量化实战课-专栏配套代码/data/`。

---
← 返回 [[程序员的量化实战课]]
