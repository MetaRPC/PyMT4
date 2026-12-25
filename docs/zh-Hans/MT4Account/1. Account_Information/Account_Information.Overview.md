# MT4Account — 账户信息 — 概览

> 账户快照与表现数据：balance/equity/margin、交易统计、净值曲线和未实现 P/L 极值。

## 📁 本组内容

* **[账户摘要](account_summary.md)** — 一次调用获取完整账户快照（余额、净值、保证金、杠杆、货币和服务器时间）。（推荐）
* **[交易统计](trade_stats.md)** — 汇总交易统计：profit factor、回撤、按市场分类的数据以及盈亏指标。
* **[未实现 P/L 极值](trade_unrealized_pl.md)** — 按未结订单统计未实现 P/L 极值（最大/最小浮动 P/L 和对应时间戳）。
* **[净值曲线](equity_history.md)** — 净值/余额数据点和期间回撤的时间序列，即净值曲线。
* **[统计、净值与交易](trade_stats_equity_history.md)** — 一次调用获取汇总统计、净值图表数据点和交易列表。

---

## 快速选择

| 方法 | 功能 |
|--------|--------------|
| `account_summary` | 一次调用获取完整账户快照（余额、净值、保证金、杠杆、货币和服务器时间）。 |
| `trade_stats` | 汇总交易统计：profit factor、回撤、按市场分类的数据以及盈亏指标。 |
| `trade_unrealized_pl` | 按未结订单统计未实现 P/L 极值（最大/最小浮动 P/L 和对应时间戳）。 |
| `equity_history` | 净值/余额数据点和期间回撤的时间序列，即净值曲线。 |
| `trade_stats_equity_history` | 一次调用获取汇总统计、净值图表数据点和交易列表。 |

---

* **返回：**[MT4Account — 总览](../MT4Account.Master.Overview.md)
