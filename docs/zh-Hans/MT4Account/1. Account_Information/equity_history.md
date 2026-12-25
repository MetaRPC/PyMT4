# 净值曲线

> balance/equity 数据点和期间回撤的时间序列，可直接绘制或导出为净值曲线。

**API Information:**

* **底层 API：** `MT4Account.equity_history(...)` （定义于 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服务：** `mt4_term_api.TradeStats`
* **RPC：** `EquityHistory(EquityHistoryRequest) -> EquityHistoryReply`
* **Payload：** `EquityHistoryData`

## 💬 核心要点

* **功能。**按时间排列的数据点，每个点包含 balance、equity、期间回撤及当时的现金流。
* **用途。**绘制净值曲线、计算最大回撤，或将表现数据导出到电子表格。
* **使用时机。**生成报告、绘图和分析回撤。

---

## 🎯 用途

* 随时间变化的 balance 和 equity（净值曲线）
* balance/equity 的期间回撤（金额和百分比）
* 每个数据点的已实现 / 未实现 P/L 和现金流
* 为图表、CSV 导出和风险报告提供数据

---

## 方法签名

```python
async def equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request 消息：**

```protobuf
message EquityHistoryRequest {
  string from = 1;              // ISO-8601 起始时间；留空表示完整历史记录
  string from_utc = 2;          // UTC 时区的 ISO-8601 起始时间
  bool exclude_same_bars = 3;   // 合并连续相同的数据点
}
```

**Payload 消息：**

```protobuf
message EquityHistoryData {
  repeated EquityPointData points = 1;
}

message EquityPointData {
  Timestamp time = 1;
  Timestamp time_utc = 2;
  double balance = 3;
  double equity = 4;
  double balance_drawdown_raw = 5;
  double balance_drawdown_relative = 6;   // 百分比
  double equity_drawdown_raw = 7;
  double equity_drawdown_relative = 8;     // 百分比
  double realized_pl = 9;
  double unrealized_pl = 10;
  double cash_flow = 11;                   // 此数据点的入金/出金金额
}
```

---

## 🔽 输入

| 参数 | 类型 | 说明 |
|-----------|------|-------------|
| `from_time` | datetime，可选 | 时间范围的起点；会序列化为 ISO-8601 字符串。省略则获取完整历史记录。 |
| `exclude_same_bars` | bool，可选 | 合并连续相同的数据点，以缩小 payload。 |
| `deadline` | datetime，可选 | gRPC 调用的绝对 UTC 截止时间。 |
| `cancellation_event` | asyncio.Event，可选 | 设置后中止请求。 |

---

## ⬆️ 输出 — `EquityHistoryData`

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `points` | `list[EquityPointData]` | 按时间排序的净值曲线数据点 |

每个 `EquityPointData` 数据项：

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | 数据点时间戳（服务器时间 / UTC） |
| `balance` | `float` | 此数据点的 balance |
| `equity` | `float` | 此数据点的 equity |
| `balance_drawdown_raw` / `_relative` | `float` | balance 回撤（金额 / 百分比） |
| `equity_drawdown_raw` / `_relative` | `float` | equity 回撤（金额 / 百分比） |
| `realized_pl` | `float` | 截至此数据点的已实现 P/L |
| `unrealized_pl` | `float` | 此数据点的浮动 P/L |
| `cash_flow` | `float` | 此数据点计入的入金/出金 |

---

## 🧩 注意事项与提示

* **回撤已预先计算。**无需自行计算期间峰值；`equity_drawdown_relative` 已给出各数据点低于历史最高值的百分比。
* **`cash_flow` 可将入金与交易盈亏分开。**如果 `balance` 增加且 `cash_flow` 同步变化，说明这是入金或出金，而不是交易结果；计算交易表现时应将其排除。
* **payload 可能很大。**长期账户会产生大量数据点；可传入 `from_time` 限定时间范围，或设置 `exclude_same_bars=True` 合并持平区间。
* **时间戳是 Protobuf Timestamp**——使用 `.ToDatetime()` 转换。
* **可与 [trade_stats](trade_stats.md) 配合使用。**用 `trade_stats` 查看关键比率，用 `equity_history` 获取曲线；也可以调用 [trade_stats_equity_history](trade_stats_equity_history.md) 一次获取两者。

---

## 🔗 使用示例

### 1）将净值曲线导出为 CSV

导出净值曲线，以便在电子表格或 Notebook 中绘图。

```python
import csv

async def export_equity_csv(account, path: str = "equity.csv"):
    data = await account.equity_history(exclude_same_bars=True)
    with open(path, "w", newline="") as f:
        w = csv.writer(f)
        w.writerow(["time_utc", "balance", "equity", "equity_dd_%"])
        for p in data.points:
            w.writerow([p.time_utc.ToDatetime().isoformat(),
                        f"{p.balance:.2f}", f"{p.equity:.2f}",
                        f"{p.equity_drawdown_relative:.2f}"])
    print(f"已将 {len(data.points)} 个数据点写入 {path}")
```

### 2）从曲线计算最大回撤

查找 equity 的最大回撤及其发生时间。

```python
async def max_drawdown(account):
    data = await account.equity_history()
    if not data.points:
        print("没有净值历史记录")
        return
    worst = max(data.points, key=lambda p: p.equity_drawdown_relative)
    when = worst.time_utc.ToDatetime()
    print(f"最大 equity 回撤：{worst.equity_drawdown_relative:.2f}% "
          f"（{worst.equity_drawdown_raw:,.2f}），发生于 {when:%Y-%m-%d %H:%M} UTC")
```

### 3）只计算交易结果（剔除入金）

使用 `cash_flow` 将交易表现与入金/出金分开计算。

```python
async def trading_pnl(account):
    data = await account.equity_history()
    if not data.points:
        return 0.0
    net_cash = sum(p.cash_flow for p in data.points)
    start, end = data.points[0].balance, data.points[-1].balance
    trading = (end - start) - net_cash
    print(f"余额 {start:,.2f} -> {end:,.2f} | 入金/出金 {net_cash:+,.2f} "
          f"| 交易 P/L {trading:+,.2f}")
    return trading
```

---

## ⚠️ 常见问题

* **payload 过大。**完整历史记录可能很大，可用 `from_time` 限定范围，或设置 `exclude_same_bars=True`；建议打印数据点数量，而不是逐条打印。
* **入金会影响原始 balance 变化值。**使用 `cash_flow` 将交易 P/L 与账户资金变动分开。
* **历史记录为空。**新账户会返回空的 `points` 列表；访问 `points[0]` / `points[-1]` 前先检查列表。

---

## 🧪 测试建议

* **正常情况（有历史记录的 demo 账户）。**`points` 非空并按时间排序；每个点的 `equity_drawdown_relative >= 0`。
* **`exclude_same_bars`。**合并后的结果数据点数量不应多于完整结果。
* **时间范围。**较新的 `from_time` 应返回少于完整历史记录的数据点。

---

## 📚 另请参阅

* [账户摘要](account_summary.md)
* [交易统计](trade_stats.md)
* [未实现 P/L 极值](trade_unrealized_pl.md)
* [统计、净值与交易](trade_stats_equity_history.md)

* **返回：**[账户信息 — 概览](Account_Information.Overview.md) · [MT4Account — 总览](../MT4Account.Master.Overview.md)
