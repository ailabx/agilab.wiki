# 大小盘轮动（vbt from_signals）

> 第二部分 · 极简回测入门 · `07_rotation_vbt_signals.py` · 143 行

- 源码：<https://github.com/ailabx/agilab/blob/master/%E7%A8%8B%E5%BA%8F%E5%91%98%E7%9A%84%E9%87%8F%E5%8C%96%E5%AE%9E%E6%88%98%E8%AF%BE-%E4%B8%93%E6%A0%8F%E9%85%8D%E5%A5%97%E4%BB%A3%E7%A0%81/07_rotation_vbt_signals.py>

## 脚本说明

```text
大小盘轮动（vectorbt from_signals 版）：沪深300 vs 创业板
规则：每天取 roc(20) 较大者，top=1 满仓；若两者 roc(20) 均 < 0，空仓。

与 07_rotation_vbt.py（from_orders targetpercent）的区别：
- 本脚本使用 vbt.Portfolio.from_signals，手动构造 entries/exits。
- 与自研 engine 使用同样的目标权重矩阵，可作为对比实现。

注意：
vectorbt 的 from_signals 在同一 bar 内同时出现 A 的 exit 和 B 的 entry 时，
即使设置 upon_long_conflict='entry'，entry 仍会被推迟到下一个 bar。
因此本版本会表现出“T+1 日买入新资产”的执行特征，
与自研 engine 的“T 日收盘满仓切换”存在差异，属于 vectorbt 的固有限制。
```

## 运行

```bash
cd 程序员的量化实战课-专栏配套代码
python 07_rotation_vbt_signals.py
```

依赖 CSV 数据位于 `程序员的量化实战课-专栏配套代码/data/`。

---
← 返回 [[程序员的量化实战课]]
