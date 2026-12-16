# 大小盘轮动：沪深300 vs 创业板

> 第二部分 · 极简回测入门 · `07_rotation.py` · 107 行

- 源码：<https://github.com/ailabx/agilab/blob/master/%E7%A8%8B%E5%BA%8F%E5%91%98%E7%9A%84%E9%87%8F%E5%8C%96%E5%AE%9E%E6%88%98%E8%AF%BE-%E4%B8%93%E6%A0%8F%E9%85%8D%E5%A5%97%E4%BB%A3%E7%A0%81/07_rotation.py>

## 脚本说明

```text
大小盘轮动：沪深300 vs 创业板
规则：每天取 roc(20) 较大者，top=1 满仓；若两者 roc(20) 均 < 0，空仓。
```

## 运行

```bash
cd 程序员的量化实战课-专栏配套代码
python 07_rotation.py
```

依赖 CSV 数据位于 `程序员的量化实战课-专栏配套代码/data/`。

---
← 返回 [[程序员的量化实战课]]
