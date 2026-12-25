# 多筆報價

> 一次呼叫取得多個商品的最新報價。

**API 資訊：**

* **低階 API：** `MT4Account.quote_many(...)`（定義於 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服務：** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteMany(QuoteManyRequest) -> QuoteManyReply`
* **Payload：** `QuoteManyData`

## 💬 核心要點

* **功能。** 批次讀取價格——一次呼叫為每個請求的商品傳回一筆 `QuoteData`。
* **用途。** 查一組商品只需一次呼叫，不必分別呼叫 N 次 [quote](quote.md)。
* **使用時機。** 儀表板、多商品策略、相關性／點差掃描。

---

## 🎯 用途

* 一次取得多個商品的報價
* 比迴圈呼叫 [quote](quote.md) 更少請求
* 每個商品的欄位與單筆報價相同

---

## 方法簽章

```python
async def quote_many(
    self,
    symbols: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**請求訊息：**

```protobuf
message QuoteManyRequest {
  repeated string symbols = 1;
}
```

**Payload 訊息：**

```protobuf
message QuoteManyData {
  repeated QuoteData quotes = 1;   // 每個商品一筆 QuoteData
}

message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;
  double low = 6;
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 輸入

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `symbols` | `list[str]` | 商品名稱，例如 `["EURUSD", "GBPUSD"]`。 |
| `deadline` | datetime，選用 | gRPC 呼叫的絕對 UTC 截止時間。 |
| `cancellation_event` | asyncio.Event，選用 | 設定後中止請求。 |

---

## ⬆️ 輸出 — `QuoteManyData`

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `quotes` | `list[QuoteData]` | 每個請求商品對應一筆報價 |

每筆 `QuoteData` 含有 `symbol`、`bid`、`ask`、`high`、`low`、`date_time` / `date_time_utc`——欄位說明見 [quote](quote.md)。

---

## 🧩 注意事項與提示

* **多個商品優先用此方法。** 一次 `quote_many` 比 N 次 `quote` 呼叫更好——請求更少，快照時間也更一致。
* **依 `symbol` 對應，不要依位置。** 請用 `q.symbol` 建立索引，不要假設回應順序與請求順序相同。
* **結構與單筆報價相同**——點差為 `ask − bid`，時間欄位是 protobuf Timestamp。
* **商品數量較多時。** 一次請求多個商品沒有問題，但清單請只放實際會用到的商品。

---

## 🔗 使用範例

### 1) 將一組報價整理成 dict

依商品名稱建立索引，查找不受順序影響。

```python
async def quote_basket(account, symbols: list[str]) -> dict[str, tuple[float, float]]:
    data = await account.quote_many(symbols)
    by_symbol = {q.symbol: (q.bid, q.ask) for q in data.quotes}
    for sym in symbols:
        bid, ask = by_symbol.get(sym, (None, None))
        print(f"{sym:<8} bid={bid} ask={ask}")
    return by_symbol
```

### 2) 依點差為商品排序

找出目前進場成本最低與最高的商品。

```python
async def spreads(account, symbols: list[str]):
    data = await account.quote_many(symbols)
    rows = sorted(((q.symbol, q.ask - q.bid) for q in data.quotes), key=lambda x: x[1])
    for sym, sp in rows:
        print(f"{sym:<8} 點差={sp:.5f}")
    return rows
```

### 3) 重新整理觀察清單快照

儀表板每次更新時，一次拉取整份觀察清單。

```python
WATCH = ["EURUSD", "GBPUSD", "USDJPY", "XAUUSD"]

async def watchlist(account):
    data = await account.quote_many(WATCH)
    for q in data.quotes:
        mid = (q.bid + q.ask) / 2
        print(f"{q.symbol:<8} {mid:.5f}  (bid {q.bid:.5f} / ask {q.ask:.5f})")
```

---

## ⚠️ 常見問題

* **不要假設順序。** 請依 `q.symbol` 對應結果；回應清單順序可能與請求不同，未知商品也可能被省略。
* **這是快照，不是串流。** 持續更新請對一組商品使用 [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md)。
* **不同商品的點差不宜直接比較。** 比較 pip 大小不同的商品時，請先換算成 pip（透過 [symbol_params_many](symbol_params_many.md)）。

---

## 🧪 測試建議

* **涵蓋範圍。** 請求 3 個有效商品時，最多傳回 3 筆報價；每筆 `symbol` 都應屬於請求清單。
* **不依賴順序。** 建立 dict 後，確認無論回應順序如何，都能依名稱查到報價。
* **與單筆報價一致。** 某商品的 `quote_many` 結果應與同一時刻另外呼叫 [quote](quote.md) 的結果相符（允許 tick 雜訊）。

---

## 📚 另請參閱

* [最新報價](quote.md)
* [報價歷史（OHLC）](quote_history.md)
* [商品 Tick 串流](../5. Streaming_Methods/on_symbol_tick.md)

* **返回：** [商品與報價 — 總覽](Symbols_Quotes.Overview.md) · [MT4Account — 總覽](../MT4Account.Master.Overview.md)
