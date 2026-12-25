# 未实现 P/L 极值

> 对每个未结订单，记录其达到过的**最高和最低浮动 P/L**（含时间戳），即常见的 MFE / MAE 走势数据。

**API Information:**

* **底层 API：** `MT4Account.trade_unrealized_pl(...)` （定义于 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服务：** `mt4_term_api.TradeStats`
* **RPC：** `TradeUnrealizedPL(TradeUnrealizedPLRequest) -> TradeUnrealizedPLReply`
* **Payload：** `TradeUnrealizedPLData`

## 💬 核心要点

* **功能。**按未结订单记录自开立以来达到的最大有利浮动 P/L（`max_unrealized_pl`）和最大不利浮动 P/L（`min_unrealized_pl`），并分别附上时间戳。
* **用途。**进行 MFE/MAE 分析——了解平仓前交易曾向有利方向运行多远，以及恢复前曾经回撤多深。
* **使用时机。**根据实际走势调整 stop-loss / take-profit 位置和跟踪逻辑。

---

## 🎯 用途

* 查看每个未结订单达到的最高利润（MFE）
* 查看每个未结订单经历的最大回撤（MAE）
* 两个极值对应的时间戳（服务器时间和 UTC）
* 根据数据决定 SL/TP 和跟踪策略

---

## 方法签名

```python
async def trade_unrealized_pl(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request 消息：**

```protobuf
message TradeUnrealizedPLRequest {
  string from = 1;       // ISO-8601 起始时间；留空表示完整历史记录
  string from_utc = 2;   // UTC 时区的 ISO-8601 起始时间
}
```

**Payload 消息：**

```protobuf
message TradeUnrealizedPLData {
  repeated TradeUnrealizedExtremaData extrema = 1;
}

message TradeUnrealizedExtremaData {
  int64 ticket = 1;
  string symbol = 2;
  Timestamp max_unrealized_time = 3;      // 达到利润峰值的时间
  Timestamp max_unrealized_time_utc = 4;
  double max_unrealized_pl = 5;           // MFE——最高浮动 P/L
  Timestamp min_unrealized_time = 6;      // 达到最大亏损的时间
  Timestamp min_unrealized_time_utc = 7;
  double min_unrealized_pl = 8;           // MAE——最低浮动 P/L
}
```

---

## 🔽 输入

| 参数 | 类型 | 说明 |
|-----------|------|-------------|
| `from_time` | datetime，可选 | 时间范围起点；会序列化为 ISO-8601 字符串。省略则获取完整历史记录。 |
| `deadline` | datetime，可选 | gRPC 调用的绝对 UTC 截止时间。 |
| `cancellation_event` | asyncio.Event，可选 | 设置后中止请求。 |

---

## ⬆️ 输出 — `TradeUnrealizedPLData`

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `extrema` | `list[TradeUnrealizedExtremaData]` | 每个订单一项走势数据 |

每个 `TradeUnrealizedExtremaData` 数据项：

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `ticket` | `int` | 订单 ticket |
| `symbol` | `str` | 品种 |
| `max_unrealized_pl` | `float` | **MFE**——达到过的最高浮动 P/L |
| `max_unrealized_time` / `_utc` | `datetime` | MFE 出现的时间（服务器时间 / UTC） |
| `min_unrealized_pl` | `float` | **MAE**——达到过的最低浮动 P/L |
| `min_unrealized_time` / `_utc` | `datetime` | MAE 出现的时间（服务器时间 / UTC） |

---

## 🧩 注意事项与提示

* **MFE 与 MAE。**`max_unrealized_pl` 表示交易曾经达到的有利程度（Maximum Favorable Excursion）；`min_unrealized_pl` 表示最大不利波动（Maximum Adverse Excursion）。两者都是订单未结期间的*浮动*值，并非最终已实现结果。
* **用它调整止损距离。**如果盈利订单通常先回撤到 −15 pips（MAE）再继续上涨，那么 −10 pip 的止损就太紧。如果 MFE 远高于实际平仓结果，说明 TP 可能设置得过近。
* **注意正负号。**`max_unrealized_pl` 通常 ≥ 0，`min_unrealized_pl` 通常 ≤ 0；但从未盈利的交易也可能有负的 MFE，不要假定它一定为正。
* **时间戳是 Protobuf Timestamp**——使用 `.ToDatetime()` 转换。
* **`from_time` 可限定数据范围**；省略时获取所有可用数据。

---

## 🔗 使用示例

### 1）MFE / MAE 表格

逐个显示订单曾向有利方向运行的幅度及最大回撤深度。

```python
async def excursion_table(account):
    data = await account.trade_unrealized_pl()
    print(f"{'Ticket':>10} {'品种':<8} {'MFE':>10} {'MAE':>10}")
    for e in data.extrema:
        print(f"{e.ticket:>10} {e.symbol:<8} {e.max_unrealized_pl:>10.2f} {e.min_unrealized_pl:>10.2f}")
```

### 2）我的止损是否设得太紧？

查找先出现浮亏、之后盈利的订单——它们的 MAE 能说明实际需要多大的止损距离。

```python
async def stop_pressure(account, threshold: float = -10.0):
    data = await account.trade_unrealized_pl()
    deep = [e for e in data.extrema if e.min_unrealized_pl <= threshold]
    deep.sort(key=lambda e: e.min_unrealized_pl)  # 最大回撤排在最前面
    print(f"有 {len(deep)} 个订单此前曾跌破 {threshold:.2f}：")
    for e in deep[:10]:
        when = e.min_unrealized_time.ToDatetime()
        print(f"  #{e.ticket} {e.symbol}：MAE {e.min_unrealized_pl:.2f}，时间 {when:%Y-%m-%d %H:%M}")
```

### 3）利润回吐检测

标出曾达到较高利润峰值的订单——这些订单可能通过跟踪止损或更早触发 TP 锁定更多利润。

```python
async def giveback(account, min_peak: float = 20.0):
    data = await account.trade_unrealized_pl()
    for e in data.extrema:
        if e.max_unrealized_pl >= min_peak:
            print(f"#{e.ticket} {e.symbol}：利润峰值 {e.max_unrealized_pl:.2f} "
                  f"（最低 {e.min_unrealized_pl:.2f}）——请检查退出/跟踪设置")
```

---

## ⚠️ 常见问题

* **仅适用于未结订单。**这些极值描述当前仍未结订单截至目前的走势；已平仓交易请使用 [orders_history](../2. Orders_History/orders_history.md) 或 [trade_stats](trade_stats.md)。
* **这是浮动值，并非已实现结果。**MFE 很高不代表你实际获得了这部分利润——这正是检查利润回吐的意义。
* **没有未结订单时为空。**无未结订单时，`extrema` 为空；请处理这种情况。

---

## 🧪 测试建议

* **存在未结订单时。**`extrema` 非空；每项都应满足 `max_unrealized_pl >= min_unrealized_pl`。
* **无未结订单时。**应无错误地返回空 `extrema` 列表。
* **检查时间戳。**`min_unrealized_time` / `max_unrealized_time` 转换后的 datetime 应晚于订单开立时间。

---

## 📚 另请参阅

* [账户摘要](account_summary.md)
* [交易统计](trade_stats.md)
* [净值曲线](equity_history.md)
* [统计、净值与交易](trade_stats_equity_history.md)

* **返回：**[账户信息 — 概览](Account_Information.Overview.md) · [MT4Account — 总览](../MT4Account.Master.Overview.md)
