# 稳健性测试套件

> 第三部分 · 轮动策略进阶 · `13_robustness_test.py` · 446 行

- 源码：<https://github.com/ailabx/agilab/blob/master/%E7%A8%8B%E5%BA%8F%E5%91%98%E7%9A%84%E9%87%8F%E5%8C%96%E5%AE%9E%E6%88%98%E8%AF%BE-%E4%B8%93%E6%A0%8F%E9%85%8D%E5%A5%97%E4%BB%A3%E7%A0%81/13_robustness_test.py>

## 脚本说明

```text
12_topn_rotation.py 的稳健性测试套件

包含：
1. 滚动窗口回测（Walk-forward / Rolling Window）
2. 参数鲁棒性测试（period × top_n × fee 网格）
3. 蒙特卡洛扰动测试
4. 样本外/前向验证

用法：
    python 13_robustness_test.py --mode=rolling
    python 13_robustness_test.py --mode=parameter
    python 13_robustness_test.py --mode=monte_carlo
    python 13_robustness_test.py --mode=out_of_sample

默认使用 12_topn_rotation.py 的扩展 ETF 池。
```

## 运行

```bash
cd 程序员的量化实战课-专栏配套代码
python 13_robustness_test.py
```

依赖 CSV 数据位于 `程序员的量化实战课-专栏配套代码/data/`。

---
← 返回 [[程序员的量化实战课]]
