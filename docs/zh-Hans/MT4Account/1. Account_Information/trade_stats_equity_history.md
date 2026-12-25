# 统计 + 净值 + 交易

> 一次往返获取统计数据、净值曲线**和**交易列表——绩效报告所需信息一应俱全。

**API Information:**

* **底层 API：** `MT4Account.trade_stats_equity_history(...)` （定义于 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服务：** `mt4_term_api.TradeStats`
* **RPC：** `TradeStatsEquityHistory(TradeStatsEquityHistoryRequest) -> TradeStatsEquityHistoryReply`
* **Payload：** `StatsWithChartsData`

## 💬 核心要点

* **功能。**一个组合 payload：包含与 [trade_stats](trade_stats.md) 相同的 `StatsData`、净值 `charts`（数据点与 [equity_history](equity_history.md) 相同），以及已平仓和未结交易列表。
* **用途。**无需分别调用三次，即可生成完整报告（统计数据 + 曲线 + 交易）。
* **使用时机。**用于报告或导出页面，需要一次获取完整且一致的数据时。

---

## 🎯 用途

* 关键统计数据（`stats`）
* 净值曲线数据点（`charts`）
* 已平仓交易（`trades`）和当前未结交易（`open_trades`）
* 一次往返获取完整报告所需数据

---

## 方法签名

```python
async def trade_stats_equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request 消息：**

```protobuf
message TradeStatsEquityHistoryRequest {
  string from = 1;              // ISO-8601 起始时间；留空表示完整历史记录
  string from_utc = 2;          // UTC 时区的 ISO-8601 起始时间
  bool exclude_same_bars = 3;   // 合并连续相同的净值数据点
}
```

**Payload 消息：**

```protobuf
message StatsWithChartsData {
  StatsData stats = 1;                         // 参见 trade_stats
  repeated EquityPointData charts = 2;         // 参见 equity_history
  repeated TradeHistoryItemData trades = 3;    // 已平仓交易
  repeated TradeHistoryItemData open_trades = 4;
}

message TradeHistoryItemData {
  int64 ticket = 1;
  string symbol = 2;
  bool is_buy = 3;
  double lots = 4;
  double open_price = 5;
  double close_price = 6;
  Timestamp open_time = 7;
  Timestamp open_time_utc = 8;
  Timestamp close_time = 9;
  Timestamp close_time_utc = 10;
  double profit = 11;
  double commission = 12;
  double swap = 13;
  string comment = 14;
}
```

---

## 🔽 输入

| 参数 | 类型 | 说明 |
|-----------|------|-------------|
| `from_time` | datetime，可选 | 时间范围起点；会序列化为 ISO-8601 字符串。省略则获取完整历史记录。 |
| `exclude_same_bars` | bool，可选 | 合并连续相同的净值数据点，以缩小 `charts`。 |
| `deadline` | datetime，可选 | gRPC 调用的绝对 UTC 截止时间。 |
| `cancellation_event` | asyncio.Event，可选 | 设置后中止请求。 |

---

## ⬆️ 输出 — `StatsWithChartsData`

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `stats` | `StatsData` | 关键统计数据——参见 [trade_stats](trade_stats.md) |
| `charts` | `list[EquityPointData]` | 净值曲线数据点——参见 [equity_history](equity_history.md) |
| `trades` | `list[TradeHistoryItemData]` | 已平仓交易 |
| `open_trades` | `list[TradeHistoryItemData]` | 当前未结交易 |

每个 `TradeHistoryItemData` 数据项：

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `ticket` | `int` | 交易 ticket |
| `symbol` | `str` | 品种 |
| `is_buy` | `bool` | True = 买入，False = 卖出 |
| `lots` | `float` | 交易量 |
| `open_price` / `close_price` | `float` | 入场 / 出场价格 |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | 入场 / 出场时间 |
| `profit` | `float` | 交易利润（不含 commission / swap） |
| `commission` / `swap` | `float` | 成本 |
| `comment` | `str` | 订单 comment |

---

## 🧩 注意事项与提示

* **一次调用，三类数据。**`stats` 是摘要，`charts` 是曲线，`trades` / `open_trades` 是交易明细；由于来自同一快照，数据保持一致。
* **每笔交易的净结果**为 `profit + commission + swap`（commission 和 swap 通常为负数）。汇总时不要漏掉这些成本。
* **`is_buy` 表示交易方向**——这里没有单独的订单类型 enum；`True` = 做多，`False` = 做空。
* **数据量可能很大。**`charts` 和 `trades` 会随账户使用时间增长；可用 `from_time` 限定范围，并设置 `exclude_same_bars=True` 合并曲线数据点。
* **需要三类数据时优先使用此方法**；只需要其中一类时，再调用对应的单独方法。

---

## 🔗 使用示例

### 1）一次往返生成完整报告

获取所有数据并打印精简的报告摘要。

```python
async def full_report(account):
    r = await account.trade_stats_equity_history(exclude_same_bars=True)
    s = r.stats
    print("── 报告 ───────────────────────────────────")
    print(f" Profit factor ：{s.profit_factor:.2f}")
    print(f" 交易次数      ：{s.trades}  （当前未结：{len(r.open_trades)}）")
    print(f" 增长          ：{s.growth_percent:+.2f}%")
    print(f" 净值数据点    ：{len(r.charts)}")
    print(f" 已平仓交易 : {len(r.trades)}")
```

### 2）近期已平仓交易表

显示最近几笔已平仓交易的方向、手数和净结果。

```python
async def recent_trades(account, n: int = 10):
    r = await account.trade_stats_equity_history()
    rows = sorted(r.trades, key=lambda t: t.close_time_utc.ToDatetime(), reverse=True)[:n]
    print(f"{'Ticket':>10} {'品种':<8} {'方向':<5} {'手数':>6} {'净结果':>10}")
    for t in rows:
        net = t.profit + t.commission + t.swap
        side = "BUY" if t.is_buy else "SELL"
        print(f"{t.ticket:>10} {t.symbol:<8} {side:<5} {t.lots:>6.2f} {net:>10.2f}")
```

### 3）当前未结敞口

直接从 `open_trades` 汇总当前未结交易（数量、手数和浮动 P/L）。

```python
async def open_exposure(account):
    r = await account.trade_stats_equity_history()
    lots = sum(t.lots for t in r.open_trades)
    floating = sum(t.profit + t.commission + t.swap for t in r.open_trades)
    print(f"未结交易：{len(r.open_trades)} | 手数：{lots:.2f} | 浮动 P/L：{floating:+.2f}")
```

---

## ⚠️ 常见问题

* **本组中数据量最大的调用。**它会返回统计数据、曲线和全部交易；请用 `from_time`、`exclude_same_bars` 限定范围，并进行汇总，避免直接打印所有明细。
* **成本需要单独计入。**`profit` 不包含 `commission` 和 `swap`；计算净盈亏时应将它们加上。
* **账户没有数据。**`trades`、`open_trades` 和 `charts` 都可能为空；索引前请先检查。

---

## 🧪 测试建议

* **正常情况（有历史记录的 demo 账户）。**相同时间范围内，`stats.trades` 应等于 `len(r.trades)`；`charts` 不应为空。
* **未结与已平仓。**`len(open_trades)` 应与 [opened_orders](../2. Orders_History/opened_orders.md) 返回的结果一致。
* **一致性。**此处的 `stats` 应与使用相同 `from_time` 单独调用 [trade_stats](trade_stats.md) 得到的结果一致。

---

## 📚 另请参阅

* [账户摘要](account_summary.md)
* [交易统计](trade_stats.md)
* [未实现 P/L 极值](trade_unrealized_pl.md)
* [净值曲线](equity_history.md)

* **返回：**[账户信息 — 概览](Account_Information.Overview.md) · [MT4Account — 总览](../MT4Account.Master.Overview.md)
