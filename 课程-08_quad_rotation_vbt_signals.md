# 四资产轮动（vbt from_signals）

> 第三部分 · 轮动策略进阶 · `08_quad_rotation_vbt_signals.py` · 159 行

- 源码：<https://github.com/ailabx/agilab/blob/master/%E7%A8%8B%E5%BA%8F%E5%91%98%E7%9A%84%E9%87%8F%E5%8C%96%E5%AE%9E%E6%88%98%E8%AF%BE-%E4%B8%93%E6%A0%8F%E9%85%8D%E5%A5%97%E4%BB%A3%E7%A0%81/08_quad_rotation_vbt_signals.py>

## 脚本说明

```text
四资产轮动策略（vectorbt from_signals 版）

规则：
- ROC 版本：每天计算 roc(20)，选最大者满仓，全 < 0 时空仓；
- Slope 版本：每天计算 polyfit 拟合斜率（归一化），选最大者满仓，全 < 0 时空仓。
```

## 运行

```bash
cd 程序员的量化实战课-专栏配套代码
python 08_quad_rotation_vbt_signals.py
```

依赖 CSV 数据位于 `程序员的量化实战课-专栏配套代码/data/`。

---
← 返回 [[程序员的量化实战课]]
