# 扩展 ETF 池 Top-N 轮动

> 第三部分 · 轮动策略进阶 · `12_topn_rotation.py` · 158 行

- 源码：<https://github.com/ailabx/agilab/blob/master/%E7%A8%8B%E5%BA%8F%E5%91%98%E7%9A%84%E9%87%8F%E5%8C%96%E5%AE%9E%E6%88%98%E8%AF%BE-%E4%B8%93%E6%A0%8F%E9%85%8D%E5%A5%97%E4%BB%A3%E7%A0%81/12_topn_rotation.py>

## 脚本说明

```text
扩展 ETF 池子 Top-N 轮动策略

标的池：
- A股：沪深300、创业板、红利低波
- 跨境：纳指100、标普500、日本225(513000/513520)、德国DAX(513030)、恒生科技、恒生ETF
- 商品：黄金
- 债券：5年期国债、5-10年期国债

规则：
- 每天计算 trend_score(25)；
- 选评分最高的 N 只等权配置；
- 只在目标权重变化日调仓。
```

## 运行

```bash
cd 程序员的量化实战课-专栏配套代码
python 12_topn_rotation.py
```

依赖 CSV 数据位于 `程序员的量化实战课-专栏配套代码/data/`。

---
← 返回 [[程序员的量化实战课]]
