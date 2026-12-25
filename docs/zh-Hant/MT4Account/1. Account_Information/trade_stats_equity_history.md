# 統計 + 淨值 + 交易

> 統計、淨值曲線**以及**交易清單——績效報告所需的一切，一次呼叫即可取得。

**API 資訊：**

* **低階 API：** `MT4Account.trade_stats_equity_history(...)`（定義於 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服務：** `mt4_term_api.TradeStats`
* **RPC:** `TradeStatsEquityHistory(TradeStatsEquityHistoryRequest) -> TradeStatsEquityHistoryReply`
* **Payload：** `StatsWithChartsData`

## 💬 核心要點

* **功能。** 組合 payload：與 [trade_stats](trade_stats.md) 相同的 `StatsData`、淨值 `charts`（資料點與 [equity_history](equity_history.md) 相同），以及已平倉與未結交易清單。
* **用途。** 不必分三次呼叫，即可建立完整報告（數字 + 曲線 + 交易）。
* **使用時機。** 報告／匯出畫面，需要一次取得完整且一致的資料時。

---

## 🎯 用途

* 關鍵統計（`stats`）
* 淨值曲線資料點（`charts`）
* 已平倉交易（`trades`）與目前未結交易（`open_trades`）
* 一次呼叫取得完整報告

---

## 方法簽章

```python
async def trade_stats_equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**請求訊息：**

```protobuf
message TradeStatsEquityHistoryRequest {
  string from = 1;              // ISO-8601 起始時間；留空表示完整歷史
  string from_utc = 2;          // UTC 的 ISO-8601 起始時間
  bool exclude_same_bars = 3;   // 合併連續相同的淨值資料點
}
```

**Payload 訊息：**

```protobuf
message StatsWithChartsData {
  StatsData stats = 1;                         // 參見 trade_stats
  repeated EquityPointData charts = 2;         // 參見 equity_history
  repeated TradeHistoryItemData trades = 3;    // 已平倉交易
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

## 🔽 輸入

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `from_time` | datetime，選填 | 時間範圍起點；會序列化為 ISO-8601 字串。省略則取得完整歷史。 |
| `exclude_same_bars` | bool，選填 | 合併連續相同的淨值資料點，以縮小 `charts`。 |
| `deadline` | datetime，選填 | gRPC 呼叫的絕對 UTC 截止時間。 |
| `cancellation_event` | asyncio.Event，選填 | 設定後中止請求。 |

---

## ⬆️ 輸出 — `StatsWithChartsData`

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `stats` | `StatsData` | 關鍵統計——參見 [trade_stats](trade_stats.md) |
| `charts` | `list[EquityPointData]` | 淨值曲線資料點——參見 [equity_history](equity_history.md) |
| `trades` | `list[TradeHistoryItemData]` | 已平倉交易 |
| `open_trades` | `list[TradeHistoryItemData]` | 目前未結交易 |

每個 `TradeHistoryItemData`：

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `ticket` | `int` | 交易單號 |
| `symbol` | `str` | 商品 |
| `is_buy` | `bool` | True = 買入，False = 賣出 |
| `lots` | `float` | 交易量 |
| `open_price` / `close_price` | `float` | 進場／出場價格 |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | 進場／出場時間 |
| `profit` | `float` | 交易利潤（不含佣金／swap） |
| `commission` / `swap` | `float` | 成本 |
| `comment` | `str` | 訂單註解 |

---

## 🧩 注意事項與提示

* **一次呼叫，三種檢視。** `stats` 是摘要，`charts` 是曲線，`trades`／`open_trades` 是原始列——因為來自同一快照，資料保持一致。
* **每筆交易的淨結果**是 `profit + commission + swap`（佣金與 swap 通常為負）。合計時不要漏掉這些成本。
* **`is_buy` 表示方向**——這裡沒有另外的訂單類型 enum；`True` = 做多，`False` = 做空。
* **資料量可能很大。** `charts` 與 `trades` 會隨帳戶使用時間增加——用 `from_time` 限定範圍，並對曲線設定 `exclude_same_bars=True`。
* **需要三者時優先用此方法**；只需要其中一項時，再呼叫對應的個別方法。

---

## 🔗 使用範例

### 1) 一次呼叫產生完整報告

取得全部資料並列印精簡的報告標題。

```python
async def full_report(account):
    r = await account.trade_stats_equity_history(exclude_same_bars=True)
    s = r.stats
    print("── 報告 ───────────────────────────────────")
    print(f" 獲利因子      ：{s.profit_factor:.2f}")
    print(f" 交易次數      ：{s.trades}  （目前未結：{len(r.open_trades)}）")
    print(f" 成長          ：{s.growth_percent:+.2f}%")
    print(f" 淨值資料點    ：{len(r.charts)}")
    print(f" 已平倉交易    ：{len(r.trades)}")
```

### 2) 近期已平倉交易表

顯示最近幾筆已平倉交易的方向、手數與淨結果。

```python
async def recent_trades(account, n: int = 10):
    r = await account.trade_stats_equity_history()
    rows = sorted(r.trades, key=lambda t: t.close_time_utc.ToDatetime(), reverse=True)[:n]
    print(f"{'單號':>10} {'商品':<8} {'方向':<5} {'手數':>6} {'淨結果':>10}")
    for t in rows:
        net = t.profit + t.commission + t.swap
        side = "買入" if t.is_buy else "賣出"
        print(f"{t.ticket:>10} {t.symbol:<8} {side:<5} {t.lots:>6.2f} {net:>10.2f}")
```

### 3) 目前未結曝險

直接從 `open_trades` 彙總目前未結交易（數量、手數、浮動 P/L）。

```python
async def open_exposure(account):
    r = await account.trade_stats_equity_history()
    lots = sum(t.lots for t in r.open_trades)
    floating = sum(t.profit + t.commission + t.swap for t in r.open_trades)
    print(f"未結交易：{len(r.open_trades)} | 手數：{lots:.2f} | 浮動：{floating:+.2f}")
```

---

## ⚠️ 常見陷阱

* **本組資料量最大的呼叫。** 它會傳回統計 + 曲線 + 每一筆交易——請用 `from_time`、`exclude_same_bars` 限定範圍，並做彙總，不要傾印所有列。
* **成本需另外計入。** `profit` 不含 `commission` 與 `swap`；計算真正淨額時要加上它們。
* **帳戶沒有資料。** `trades`、`open_trades` 與 `charts` 都可能為空——索引前先檢查。

---

## 🧪 測試建議

* **成功路徑（有歷史的模擬帳戶）。** 相同時間範圍內，`stats.trades` 等於 `len(r.trades)`；`charts` 非空。
* **未結與已平倉。** `len(open_trades)` 應與 [opened_orders](../2. Orders_History/opened_orders.md) 回報的結果一致。
* **一致性。** 此處的 `stats` 應等於使用相同 `from_time` 單獨呼叫 [trade_stats](trade_stats.md) 的結果。

---

## 📚 另請參閱

* [帳戶摘要](account_summary.md)
* [交易統計](trade_stats.md)
* [未實現 P/L 極值](trade_unrealized_pl.md)
* [淨值曲線](equity_history.md)

* **返回：** [帳戶資訊 — 概覽](Account_Information.Overview.md) · [MT4Account — 總覽](../MT4Account.Master.Overview.md)
