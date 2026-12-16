# 极简再平衡回测

> 第二部分 · 极简回测入门 · `05_rebalance.py` · 127 行

- 源码：<https://github.com/ailabx/agilab/blob/master/%E7%A8%8B%E5%BA%8F%E5%91%98%E7%9A%84%E9%87%8F%E5%8C%96%E5%AE%9E%E6%88%98%E8%AF%BE-%E4%B8%93%E6%A0%8F%E9%85%8D%E5%A5%97%E4%BB%A3%E7%A0%81/05_rebalance.py>

## 脚本说明

```text
极简再平衡回测：支持 N 个资产按目标权重周期性再平衡。

示例：
    python 05_rebalance.py --weights='050002.OF.csv:0.6,000218.OF.csv:0.4' --freq=M
```

## 运行

```bash
cd 程序员的量化实战课-专栏配套代码
python 05_rebalance.py
```

依赖 CSV 数据位于 `程序员的量化实战课-专栏配套代码/data/`。

---
← 返回 [[程序员的量化实战课]]
