# 淨值曲線

> 餘額／淨值資料點與期間回撤的時間序列——可直接繪圖或匯出的淨值曲線。

**API 資訊：**

* **低階 API：** `MT4Account.equity_history(...)`（定義於 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服務：** `mt4_term_api.TradeStats`
* **RPC:** `EquityHistory(EquityHistoryRequest) -> EquityHistoryReply`
* **Payload：** `EquityHistoryData`

## 💬 核心要點

* **功能。** 依時間排列的資料點清單，每個點包含餘額、淨值、期間回撤，以及當時的現金流。
* **用途。** 繪製淨值曲線、衡量最大回撤，或將表現資料匯出到試算表。
* **使用時機。** 產生報告、繪圖與回撤分析。

---

## 🎯 用途

* 隨時間變化的餘額與淨值（曲線）
* 期間餘額／淨值回撤（金額與 %）
* 每個資料點的已實現／未實現 P/L 與現金流
* 提供圖表、CSV 匯出與風險報告所需資料

---

## 方法簽章

```python
async def equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**請求訊息：**

```protobuf
message EquityHistoryRequest {
  string from = 1;              // ISO-8601 起始時間；留空表示完整歷史
  string from_utc = 2;          // UTC 的 ISO-8601 起始時間
  bool exclude_same_bars = 3;   // 合併連續相同的資料點
}
```

**Payload 訊息：**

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
  double cash_flow = 11;                   // 此資料點的入金／出金
}
```

---

## 🔽 輸入

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `from_time` | datetime，選填 | 時間範圍起點；會序列化為 ISO-8601 字串。省略則取得完整歷史。 |
| `exclude_same_bars` | bool，選填 | 合併連續相同的資料點，以縮小 payload。 |
| `deadline` | datetime，選填 | gRPC 呼叫的絕對 UTC 截止時間。 |
| `cancellation_event` | asyncio.Event，選填 | 設定後中止請求。 |

---

## ⬆️ 輸出 — `EquityHistoryData`

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `points` | `list[EquityPointData]` | 依時間排序的淨值曲線資料點 |

每個 `EquityPointData`：

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | 資料點時間戳記（伺服器／UTC） |
| `balance` | `float` | 此資料點的餘額 |
| `equity` | `float` | 此資料點的淨值 |
| `balance_drawdown_raw` / `_relative` | `float` | 餘額回撤（金額／%） |
| `equity_drawdown_raw` / `_relative` | `float` | 淨值回撤（金額／%） |
| `realized_pl` | `float` | 截至此資料點的已實現 P/L |
| `unrealized_pl` | `float` | 此資料點的浮動 P/L |
| `cash_flow` | `float` | 此資料點計入的入金／出金 |

---

## 🧩 注意事項與提示

* **回撤已預先計算。** 不必自行推算期間峰值——`equity_drawdown_relative` 已是各資料點低於高水位的 %。
* **`cash_flow` 可將入金與交易分開。** 若 `balance` 跳動且 `cash_flow` 同步變化，代表這是入金／出金，不是交易——衡量交易表現時應排除。
* **此 payload 可能很大。** 長期帳戶會有許多資料點；可傳入 `from_time` 限定範圍，及／或設定 `exclude_same_bars=True` 去掉持平區段。
* **時間戳記是 protobuf Timestamp**——請用 `.ToDatetime()` 轉換。
* **可與 [trade_stats](trade_stats.md) 搭配。** 用 `trade_stats` 取得關鍵比率、用 `equity_history` 取得曲線，或呼叫 [trade_stats_equity_history](trade_stats_equity_history.md) 一次取得兩者。

---

## 🔗 使用範例

### 1) 將曲線匯出為 CSV

匯出淨值曲線，以便在試算表或 notebook 中繪圖。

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
    print(f"已寫入 {len(data.points)} 個資料點 -> {path}")
```

### 2) 從曲線計算最大回撤

找出最深的淨值回撤及其發生時間。

```python
async def max_drawdown(account):
    data = await account.equity_history()
    if not data.points:
        print("沒有淨值歷史")
        return
    worst = max(data.points, key=lambda p: p.equity_drawdown_relative)
    when = worst.time_utc.ToDatetime()
    print(f"最大淨值回撤：{worst.equity_drawdown_relative:.2f}% "
          f"（{worst.equity_drawdown_raw:,.2f}），時間 {when:%Y-%m-%d %H:%M} UTC")
```

### 3) 只計算交易結果（剔除入金）

使用 `cash_flow` 將交易表現與入金／出金分開。

```python
async def trading_pnl(account):
    data = await account.equity_history()
    if not data.points:
        return 0.0
    net_cash = sum(p.cash_flow for p in data.points)
    start, end = data.points[0].balance, data.points[-1].balance
    trading = (end - start) - net_cash
    print(f"餘額 {start:,.2f} -> {end:,.2f} | 入金／出金 {net_cash:+,.2f} "
          f"| 交易 P/L {trading:+,.2f}")
    return trading
```

---

## ⚠️ 常見陷阱

* **payload 過大。** 完整歷史可能很大——用 `from_time` 及／或 `exclude_same_bars=True` 限定範圍；列印資料點數量，不要逐筆列印。
* **入金會扭曲原始餘額差額。** 用 `cash_flow` 將交易 P/L 與帳戶資金進出分開。
* **歷史為空。** 全新帳戶會傳回空的 `points` 清單——索引 `points[0]` / `points[-1]` 前先檢查。

---

## 🧪 測試建議

* **成功路徑（有歷史的模擬帳戶）。** `points` 非空且依時間排序；每個點的 `equity_drawdown_relative >= 0`。
* **`exclude_same_bars`。** 合併後的呼叫傳回的資料點數不會多於完整呼叫。
* **時間範圍。** 較近的 `from_time` 傳回的資料點少於完整歷史。

---

## 📚 另請參閱

* [帳戶摘要](account_summary.md)
* [交易統計](trade_stats.md)
* [未實現 P/L 極值](trade_unrealized_pl.md)
* [統計 + 淨值 + 交易](trade_stats_equity_history.md)

* **返回：** [帳戶資訊 — 概覽](Account_Information.Overview.md) · [MT4Account — 總覽](../MT4Account.Master.Overview.md)
