# 交易統計

> 一次呼叫取得彙總交易統計：獲利因子、勝／負、回撤、期望值，以及各市場明細。

**API 資訊：**

* **低階 API：** `MT4Account.trade_stats(...)`（定義於 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服務：** `mt4_term_api.TradeStats`
* **RPC:** `TradeStats(TradeStatsRequest) -> TradeStatsReply`
* **Payload：** `StatsData`

## 💬 核心要點

* **功能。** 彙總你的交易表現：關鍵比率、回撤，以及各市場明細。
* **用途。** 儀表板或每週檢討所需的數字——不必從原始歷史自行計算。
* **使用時機。** 產生報告、定期檢查表現，或顯示「目前表現如何？」的畫面。

---

## 🎯 用途

* 獲利因子、期望值、Sharpe 比率、GHPR、Z-score
* 勝／負次數與百分比
* 餘額與淨值回撤（絕對值與相對值）
* 各市場明細（交易次數、手數、利潤、勝率）
* 帳戶合計：入金、出金、成長 %

---

## 方法簽章

```python
async def trade_stats(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**請求訊息：**

```protobuf
message TradeStatsRequest {
  string from = 1;       // ISO-8601 起始時間；留空表示完整歷史
  string from_utc = 2;   // UTC 的 ISO-8601 起始時間
}
```

**Payload 訊息（頂層）：**

```protobuf
message StatsData {
  TradeSummaryData summary = 1;              // 未結／當日／當週／當月／總利潤
  double max_balance_drawdown_raw = 2;
  double max_balance_drawdown_relative = 3;  // 百分比
  double max_equity_drawdown_raw = 4;
  double max_equity_drawdown_relative = 5;   // 百分比
  repeated MarketTradeCountData markets = 6; // 依商品分類的明細
  ProfitabilityData profitability = 7;       // 勝／負次數與百分比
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
  ExpectancyData expectancy = 24;            // pip 與金額
  double ghpr = 25;                          // 幾何持有期報酬率
  int64 trades = 26;
  double growth_percent = 27;
  double deposits = 28;
  double withdrawals = 29;
}
```

---

## 🔽 輸入

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `from_time` | datetime，選填 | 時間範圍起點；會序列化為 ISO-8601 字串。省略則取得完整歷史。 |
| `deadline` | datetime，選填 | gRPC 呼叫的絕對 UTC 截止時間。 |
| `cancellation_event` | asyncio.Event，選填 | 設定後中止請求。 |

---

## ⬆️ 輸出 — `StatsData`

主要**純量**：

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `profit_factor` | `float` | 總利潤 ÷ 總虧損（> 1 表示獲利） |
| `expectancy` | `ExpectancyData` | 每筆交易的預期結果（`.pips`、`.dollar`） |
| `sharpe_ratio` | `float` | 風險調整後報酬 |
| `ghpr` | `float` | 幾何持有期報酬率 |
| `standard_deviation` | `float` | 交易結果的標準差 |
| `pips` / `lots` / `comissions` | `float` | 總 pip 數、交易手數、佣金 |
| `trades` | `int` | 交易總次數 |
| `growth_percent` | `float` | 帳戶成長，% |
| `deposits` / `withdrawals` | `float` | 以入金貨幣計的合計 |
| `max_balance_drawdown_raw` | `float` | 最差餘額回撤（金額） |
| `max_balance_drawdown_relative` | `float` | 最差餘額回撤（%） |
| `max_equity_drawdown_raw` | `float` | 最差淨值回撤（金額） |
| `max_equity_drawdown_relative` | `float` | 最差淨值回撤（%） |
| `average_trade_length` | `str` | 平均持有時間 |

巢狀**子訊息**：

| 欄位 | 訊息 | 關鍵欄位 |
|-------|---------|-----------|
| `summary` | `TradeSummaryData` | `open_trades`, `open_profit`, `day_profit`, `week_profit`, `month_profit`, `total_profit` |
| `profitability` | `ProfitabilityData` | `won_trades`, `won_trades_percent`, `lost_trades`, `lost_trades_percent` |
| `markets` (repeated) | `MarketTradeCountData` | `market_name`, `count`, `lots`, `profit`, `win_rate`, `won_count`, `lost_count` |
| `average_win` / `average_lost` | `AveragePipsUsdData` | `average_pips`, `average_usd` |
| `longs_won` / `shorts_won` | `WonData` | `won_count`, `all`, `won_persent` |
| `best_trade` / `worst_trade` | `ProfitData` | `tiket`, `date`, `profit` |

---

## 🧩 注意事項與提示

* **`summary` 是「今日／本週／本月」區塊**——適合精簡的 P/L 小工具，與累計比率分開顯示。
* **回撤有兩種：** 餘額與淨值，各自提供原始金額與相對 %。風險評估通常更看重淨值回撤。
* **`markets` 是依商品的歸因**——走訪此欄位即可看出哪些商品實際獲利或虧損。
* **注意 proto 拼寫。** 欄位名稱保留伺服器原始拼寫：`comissions`、`tiket`、`won_persent`——請原樣使用。
* **`from_time` 會縮小時間範圍。** 省略則統計完整帳戶歷史；傳入後可限定統計期間（例如本月）——會以 ISO-8601 字串送出。
* **可與 [equity_history](equity_history.md) 搭配。** 用 `trade_stats` 取得數字、用 `equity_history` 取得曲線，或呼叫 [trade_stats_equity_history](trade_stats_equity_history.md) 一次取得兩者。

---

## 🔗 使用範例

### 1) 每週表現報告

把統計結果整理成易讀的報告列——適合寫入日誌或發到頻道。

```python
async def performance_report(account):
    s = await account.trade_stats()
    p = s.profitability
    win_rate = p.won_trades_percent
    print("── 表現 ──────────────────────────────")
    print(f" 交易次數      ：{s.trades}  （勝率 {win_rate:.1f}%）")
    print(f" 獲利因子      ：{s.profit_factor:.2f}")
    print(f" 期望值        ：每筆交易 {s.expectancy.dollar:+.2f}")
    print(f" 成長          ：{s.growth_percent:+.2f}%")
    print(f" 最大回撤（淨值）：{s.max_equity_drawdown_relative:.1f}%"
          f"  （{s.max_equity_drawdown_raw:,.2f}）")
    print(f" 本週          ：{s.summary.week_profit:+,.2f}")
```

### 2) 哪些市場有獲利？

依市場明細排序，以便減少虧損市場並加大獲利市場的部位。

```python
async def markets_by_profit(account, top: int = 5):
    s = await account.trade_stats()
    rows = sorted(s.markets, key=lambda m: m.profit, reverse=True)
    print(f"{'商品':<10}{'交易數':>7}{'勝率':>7}{'利潤':>12}")
    for m in rows[:top]:
        print(f"{m.market_name:<10}{m.count:>7}{m.win_rate:>6.1f}%{m.profit:>12,.2f}")
    worst = rows[-1] if rows else None
    if worst and worst.profit < 0:
        print(f"最差：{worst.market_name}（{worst.profit:,.2f}）——請檢視或停用")
```

### 3) 本月至今的狀態檢查

將統計範圍限定為本月，並在獲利因子偏弱時標示。

```python
from datetime import datetime, timezone

async def month_health(account, min_profit_factor: float = 1.2) -> bool:
    start = datetime.now(timezone.utc).replace(day=1, hour=0, minute=0, second=0, microsecond=0)
    s = await account.trade_stats(from_time=start)
    ok = s.profit_factor >= min_profit_factor
    print(f"本月至今：交易數={s.trades} PF={s.profit_factor:.2f} "
          f"結果={s.summary.month_profit:+,.2f} -> {'正常' if ok else '偏弱'}")
    return ok
```

---

## ⚠️ 常見陷阱

* **歷史為空。** 沒有已平倉交易的全新帳戶會傳回全零統計——計算時要防止除以零（例如 `trades == 0` 時不要依賴 `profit_factor`）。
* **資料量可能較大。** `markets` 清單會隨交易商品數量增加；可以彙總顯示，不必全部列印。
* **特殊拼寫。** `comissions`、`tiket`、`won_persent` 是實際欄位名稱——看起來像拼錯的屬性存取才是正確的。
* **留意統計範圍。** 數字對應 `from_time` 指定的期間（省略則為完整歷史）——不要把單月結果與累計結果直接比較。

---

## 🧪 測試建議

* **成功路徑（有歷史的模擬帳戶）。** `trades > 0`、`profit_factor` 為有限數值，且 `len(markets) >= 1`。
* **全新帳戶。** 沒有已平倉交易時，確認呼叫仍成功，且報告能處理零值而不會除以零。
* **時間範圍。** 將 `from_time` 分別設為今天與一年前，應得到不同的 `trades` 次數；限定範圍的次數應 ≤ 完整次數。

---

## 📚 另請參閱

* [帳戶摘要](account_summary.md)
* [未實現 P/L 極值](trade_unrealized_pl.md)
* [淨值曲線](equity_history.md)
* [統計 + 淨值 + 交易](trade_stats_equity_history.md)

* **返回：** [帳戶資訊 — 概覽](Account_Information.Overview.md) · [MT4Account — 總覽](../MT4Account.Master.Overview.md)
