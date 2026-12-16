# 短动量轮动 + 波动率仓位

> 第六部分 · 引擎对照与大池扩展 · `33_short_momentum_overlay.py` · 396 行

- 源码：<https://github.com/ailabx/agilab/blob/master/%E7%A8%8B%E5%BA%8F%E5%91%98%E7%9A%84%E9%87%8F%E5%8C%96%E5%AE%9E%E6%88%98%E8%AF%BE-%E4%B8%93%E6%A0%8F%E9%85%8D%E5%A5%97%E4%BB%A3%E7%A0%81/33_short_momentum_overlay.py>

## 脚本说明

```text
33_short_momentum_overlay.py — 短动量轮动 + 波动率仓位：行业 ETF 增强

32 课证明：20 日 trend_score 在行业池上太慢（A 股行业是 2-4 周脉冲）。
本课验证互补频段：

  信号：10 日动量截面排序（已验证多空 +0.15%/5日，折年化 ~7.5%）
  仓位：波动率倒数加权（高波动行业少配——用户"行业波动像个股"直觉的落地）
  换仓：5 日（对齐信号半衰期）
  风控：池 20 日动量中位数 ≤0 空仓（gate，同 32 课）

三组对照：
  A 旧池 15 只 trend_score 主干（费率万5，对照）
  B 短动量行业轮动 单独跑（增强本体验证）
  C 主干 + 短动量叠层（各 50% 资金，最终架构）

诚实口径：T 日信号 → T+1 收盘成交，单边费率。

用法:
    python 33_short_momentum_overlay.py
    python 33_short_momentum_overlay.py --fee 0.0005 --mom-days 10 --top-k 3
```

## 运行

```bash
cd 程序员的量化实战课-专栏配套代码
python 33_short_momentum_overlay.py
```

依赖 CSV 数据位于 `程序员的量化实战课-专栏配套代码/data/`。

---
← 返回 [[程序员的量化实战课]]
