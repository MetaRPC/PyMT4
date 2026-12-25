# 交易统计

> 一次调用获取汇总交易统计：profit factor、盈亏、回撤、expectancy 以及各市场明细。

**API Information:**

* **底层 API：** `MT4Account.trade_stats(...)` （定义于 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服务：** `mt4_term_api.TradeStats`
* **RPC：** `TradeStats(TradeStatsRequest) -> TradeStatsReply`
* **Payload：** `StatsData`

## 💬 核心要点

* **功能。**汇总交易表现，包括关键比率、回撤和各市场明细。
* **用途。**提供仪表盘或每周复盘所需的数据，无需从原始历史记录自行计算。
* **使用时机。**生成报告、定期检查表现，或展示“当前交易表现如何”的页面。

---

## 🎯 用途

* Profit factor、expectancy、Sharpe ratio、GHPR 和 Z-score
* 盈利/亏损次数及其百分比
* Balance 和 equity 回撤（绝对值和相对值）
* 各市场明细（交易次数、手数、利润、胜率）
* 账户总计：入金、出金和增长百分比

---

## 方法签名

```python
async def trade_stats(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request 消息：**

```protobuf
message TradeStatsRequest {
  string from = 1;       // ISO-8601 起始时间；留空表示完整历史记录
  string from_utc = 2;   // UTC 时区的 ISO-8601 起始时间
}
```

**Payload 消息（顶层）：**

```protobuf
message StatsData {
  TradeSummaryData summary = 1;              // 未结订单/当日/当周/当月/总利润
  double max_balance_drawdown_raw = 2;
  double max_balance_drawdown_relative = 3;  // 百分比
  double max_equity_drawdown_raw = 4;
  double max_equity_drawdown_relative = 5;   // 百分比
  repeated MarketTradeCountData markets = 6; // 按品种分类的明细
  ProfitabilityData profitability = 7;       // 盈利/亏损次数及其百分比
  double pips = 8;
  double lots = 9;
  double comissions = 10;
  AveragePipsUsdData average_win = 11;
  AveragePipsUsdData average_lost = 12;
  WonData longs_won = 13;
  WonData shorts_won = 14;
  ProfitData best_trade = 15;
  ProfitData worst_trade = 16;
  ProfitData best_trade_pips = 17;
  ProfitData worst_trade_pips = 18;
  string average_trade_length = 19;
  double profit_factor = 20;
  double standard_deviation = 21;
  double sharpe_ratio = 22;
  ZScoreData z_score = 23;
  ExpectancyData expectancy = 24;            // pip 和金额
  double ghpr = 25;                          // 几何持有期收益率
  int64 trades = 26;
  double growth_percent = 27;
  double deposits = 28;
  double withdrawals = 29;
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

## ⬆️ 输出 — `StatsData`

主要**标量字段**：

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `profit_factor` | `float` | 总利润 ÷ 总亏损（> 1 表示盈利） |
| `expectancy` | `ExpectancyData` | 每笔交易的预期结果（`.pips`、`.dollar`） |
| `sharpe_ratio` | `float` | 风险调整后收益 |
| `ghpr` | `float` | 几何持有期收益率 |
| `standard_deviation` | `float` | 交易结果的标准差 |
| `pips` / `lots` / `comissions` | `float` | 总 pip 数、交易手数和佣金 |
| `trades` | `int` | 交易总次数 |
| `growth_percent` | `float` | 账户增长百分比 |
| `deposits` / `withdrawals` | `float` | 以入金币种计的总额 |
| `max_balance_drawdown_raw` | `float` | 最大 balance 回撤（金额） |
| `max_balance_drawdown_relative` | `float` | 最大 balance 回撤（百分比） |
| `max_equity_drawdown_raw` | `float` | 最大 equity 回撤（金额） |
| `max_equity_drawdown_relative` | `float` | 最大 equity 回撤（百分比） |
| `average_trade_length` | `str` | 平均持有时间 |

嵌套的**子消息**：

| 字段 | 消息 | 关键字段 |
|-------|---------|-----------|
| `summary` | `TradeSummaryData` | `open_trades`, `open_profit`, `day_profit`, `week_profit`, `month_profit`, `total_profit` |
| `profitability` | `ProfitabilityData` | `won_trades`, `won_trades_percent`, `lost_trades`, `lost_trades_percent` |
| `markets` (repeated) | `MarketTradeCountData` | `market_name`, `count`, `lots`, `profit`, `win_rate`, `won_count`, `lost_count` |
| `average_win` / `average_lost` | `AveragePipsUsdData` | `average_pips`, `average_usd` |
| `longs_won` / `shorts_won` | `WonData` | `won_count`, `all`, `won_persent` |
| `best_trade` / `worst_trade` | `ProfitData` | `tiket`, `date`, `profit` |

---

## 🧩 注意事项与提示

* **`summary` 包含“当日/本周/本月”数据**——适合用作精简的 P/L 小组件，与累计比率分开显示。
* **回撤分为两类：**balance 回撤和 equity 回撤，各自提供金额和相对百分比。风险评估通常更关注 equity 回撤。
* **`markets` 提供按品种分类的数据**——遍历该字段即可查看哪些品种实际盈利或亏损。
* **注意 proto 中的拼写。**字段名保留了服务器原始拼写：`comissions`、`tiket`、`won_persent`，使用时不要更改。
* **`from_time` 用于限定时间范围。**省略时统计完整账户历史；传入该参数可限定统计周期（例如本月），参数会以 ISO-8601 字符串发送。
* **可与 [equity_history](equity_history.md) 搭配。**使用 `trade_stats` 获取统计数据，使用 `equity_history` 获取曲线；也可调用 [trade_stats_equity_history](trade_stats_equity_history.md) 一次获取两者。

---

## 🔗 使用示例

### 1）每周表现报告

将统计结果整理成易读的报告行，方便写入日志或发送到频道。

```python
async def performance_report(account):
    s = await account.trade_stats()
    p = s.profitability
    win_rate = p.won_trades_percent
    print("── 表现 ──────────────────────────────")
    print(f" 交易次数      ：{s.trades}  （胜率 {win_rate:.1f}%）")
    print(f" Profit factor ：{s.profit_factor:.2f}")
    print(f" Expectancy    ：每笔交易 {s.expectancy.dollar:+.2f}")
    print(f" 增长          ：{s.growth_percent:+.2f}%")
    print(f" 最大回撤（净值）：{s.max_equity_drawdown_relative:.1f}%"
          f"（{s.max_equity_drawdown_raw:,.2f}）")
    print(f" 本周盈亏      ：{s.summary.week_profit:+,.2f}")
```

### 2）哪些市场有盈利？

按市场明细排序，以便减少亏损市场的投入并增加盈利市场的仓位。

```python
async def markets_by_profit(account, top: int = 5):
    s = await account.trade_stats()
    rows = sorted(s.markets, key=lambda m: m.profit, reverse=True)
    print(f"{'品种':<10}{'交易数':>7}{'胜率':>7}{'利润':>12}")
    for m in rows[:top]:
        print(f"{m.market_name:<10}{m.count:>7}{m.win_rate:>6.1f}%{m.profit:>12,.2f}")
    worst = rows[-1] if rows else None
    if worst and worst.profit < 0:
        print(f"表现最差：{worst.market_name}（{worst.profit:,.2f}）——请复查或停用")
```

### 3）月初至今的表现检查

将统计范围限定为本月，并在 profit factor 偏低时发出提醒。

```python
from datetime import datetime, timezone

async def month_health(account, min_profit_factor: float = 1.2) -> bool:
    start = datetime.now(timezone.utc).replace(day=1, hour=0, minute=0, second=0, microsecond=0)
    s = await account.trade_stats(from_time=start)
    ok = s.profit_factor >= min_profit_factor
    print(f"本月至今：交易数={s.trades} PF={s.profit_factor:.2f} "
          f"结果={s.summary.month_profit:+,.2f} -> {'正常' if ok else '偏弱'}")
    return ok
```

---

## ⚠️ 常见问题

* **历史记录为空。**没有已平仓交易的新账户会返回全零统计数据；计算时要防止除零（例如 `trades == 0` 时不要依赖 `profit_factor`）。
* **数据量可能较大。**`markets` 列表会随交易品种数量增加；可以汇总显示，而不必全部打印。
* **特殊拼写。**`comissions`、`tiket`、`won_persent` 是实际字段名，看起来像拼写错误的属性名称也必须照此使用。
* **留意统计范围。**结果对应 `from_time` 指定的时间段（省略时为完整历史）；不要将月度结果与累计结果直接比较。

---

## 🧪 测试建议

* **正常情况（有历史记录的 demo 账户）。**`trades > 0`，`profit_factor` 为有限数值，且 `len(markets) >= 1`。
* **新账户。**没有已平仓交易时，确认调用仍成功，报告能正确处理零值且不会除零。
* **时间范围。**将 `from_time` 分别设为今天和一年前，应得到不同的 `trades` 数量；限定范围的数量应小于或等于完整历史数量。

---

## 📚 另请参阅

* [账户摘要](account_summary.md)
* [未实现 P/L 极值](trade_unrealized_pl.md)
* [净值曲线](equity_history.md)
* [统计、净值与交易](trade_stats_equity_history.md)

* **返回：**[账户信息 — 概览](Account_Information.Overview.md) · [MT4Account — 总览](../MT4Account.Master.Overview.md)
