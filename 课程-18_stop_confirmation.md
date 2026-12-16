# 止损后需趋势确认再买入

> 第四部分 · 风险管理与最终策略 · `18_stop_confirmation.py` · 378 行

- 源码：<https://github.com/ailabx/agilab/blob/master/%E7%A8%8B%E5%BA%8F%E5%91%98%E7%9A%84%E9%87%8F%E5%8C%96%E5%AE%9E%E6%88%98%E8%AF%BE-%E4%B8%93%E6%A0%8F%E9%85%8D%E5%A5%97%E4%BB%A3%E7%A0%81/18_stop_confirmation.py>

## 脚本说明

```text
ETF 趋势轮动 + 仓位风险管理：止损后需确认上升趋势（MA5>MA20 且 close>MA5）才能重新买入

用法：
    python 18_stop_confirmation.py --top-n=2 --period=25
```

## 运行

```bash
cd 程序员的量化实战课-专栏配套代码
python 18_stop_confirmation.py
```

依赖 CSV 数据位于 `程序员的量化实战课-专栏配套代码/data/`。

---
← 返回 [[程序员的量化实战课]]
