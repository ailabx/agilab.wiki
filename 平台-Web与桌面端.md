# Web 与桌面端

| 入口 | 启动 | 说明 |
|---|---|---|
| `main.py` | `python main.py` | 桌面主窗口（wxPython + WebView 内嵌 FastAPI） |
| `main.py --server` | `python main.py --server` | 仅启动 FastAPI Web 服务，`http://localhost:8765` |
| `backend/server.py` | `python backend/server.py` | 单独启动 Web 服务 |
| `main-cli.py` | `python main-cli.py` | AgentOS（默认 127.0.0.1:7777） |

## backend/ 服务模块

| 文件 | 作用 |
|---|---|
| `server.py` | FastAPI + Jinja2 模板渲染 |
| `data_summary.py` | 本地数据资产概览（股票数、最新日线日期等） |
| `etf_screening_service.py` | ETF 筛选（区间收益、按类型分类） |
| `fund_screening_service.py` | 场外基金筛选（多区间年化） |
| `screening_service.py` | 指标选股（读因子宽表） |
| `strategy_backtest_service.py` | 内置策略 TOML → 回测结果 |
| `factor_analysis_api.py` | 单因子分析 API |
| `_stock_backtest_runner.py` | 个股回测子进程 runner |

`gui/mainframe.py`：主窗口，工具栏按钮（设置 / 因子库 / 仪表盘 / 因子挖掘）。

## 相关页面

- [[平台架构]]
