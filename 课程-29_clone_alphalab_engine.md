# 克隆 alphalab 引擎细节做对照

> 第六部分 · 引擎对照与大池扩展 · `29_clone_alphalab_engine.py` · 309 行

- 源码：<https://github.com/ailabx/agilab/blob/master/%E7%A8%8B%E5%BA%8F%E5%91%98%E7%9A%84%E9%87%8F%E5%8C%96%E5%AE%9E%E6%88%98%E8%AF%BE-%E4%B8%93%E6%A0%8F%E9%85%8D%E5%A5%97%E4%BB%A3%E7%A0%81/29_clone_alphalab_engine.py>

## 脚本说明

```text
克隆 alphalab 引擎细节，与自研引擎对比

关键差异：
- 权重只打到 98% (WeightEqually: w = 0.98 / n)
- 整数股约束 (volume = diff_value // price)
- SelectTopK buffer 机制 (X=1, strict=True)
- 手续费按买卖各扣一次，但在 order_target_percent 层面计算
```

## 运行

```bash
cd 程序员的量化实战课-专栏配套代码
python 29_clone_alphalab_engine.py
```

依赖 CSV 数据位于 `程序员的量化实战课-专栏配套代码/data/`。

---
← 返回 [[程序员的量化实战课]]
