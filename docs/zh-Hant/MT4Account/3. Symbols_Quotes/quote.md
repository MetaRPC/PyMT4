# 最新報價

> 單一商品的最新報價——bid、ask、當日最高／最低價與時間戳記。

**API 資訊：**

* **低階 API：** `MT4Account.quote(...)`（定義於 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服務：** `mt4_term_api.MarketInfo`
* **RPC:** `Quote(QuoteRequest) -> QuoteReply`
* **Payload：** `QuoteData`

## 💬 核心要點

* **功能。** 一次讀取單一商品的價格：目前的 `bid`/`ask`、交易時段的 `high`/`low`，以及報價時間。
* **用途。** 下單或管理訂單前先讀取市場價格。
* **使用時機。** 單次讀取。若需要持續行情，請使用 [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md)。

---

## 🎯 用途

* 商品目前的 bid / ask
* 交易時段最高價 / 最低價
* 報價時間戳記（伺服器時間 / UTC）
* 計算點差並檢查是否可交易

---

## 方法簽章

```python
async def quote(
    self,
    symbol: str,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**請求訊息：**

```protobuf
message QuoteRequest {
  string symbol = 1;
}
```

**Payload 訊息：**

```protobuf
message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;      // 交易時段最高價
  double low = 6;       // 交易時段最低價
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 輸入

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `symbol` | `str` | 商品名稱，例如 `"EURUSD"`。 |
| `deadline` | datetime，選用 | gRPC 呼叫的絕對 UTC 截止時間。 |
| `cancellation_event` | asyncio.Event，選用 | 設定後中止請求。 |

---

## ⬆️ 輸出 — `QuoteData`

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `symbol` | `str` | 商品 |
| `bid` | `float` | 目前 bid（你以此價格賣出） |
| `ask` | `float` | 目前 ask（你以此價格買入） |
| `high` / `low` | `float` | 交易時段最高價 / 最低價 |
| `date_time` / `date_time_utc` | `datetime` | 報價時間（伺服器時間 / UTC） |

---

## 🧩 注意事項與提示

* **點差 = `ask − bid`。** 這是價格差；若要以 pip 表示，請除以該商品的 pip 大小。
* **買入看 ask，賣出看 bid。** 市價買單約在 `ask` 成交，市價賣單約在 `bid` 成交——點差是進場當下的成本。
* **時間欄位是 `date_time`**（不是 `time`）。其型別為 protobuf Timestamp——請用 `.ToDatetime()` 轉換。
* **每次呼叫查一個商品。** 多個商品請用 [quote_many](quote_many.md)；即時串流請用 [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md)。
* **Market Watch。** 若經紀商沒有傳回價格，可能需要先選取該商品——見 [symbol_select](symbol_select.md)。

---

## 🔗 使用範例

### 1) Bid / ask / 點差

```python
async def show_quote(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    print(f"{q.symbol}: bid={q.bid:.5f} ask={q.ask:.5f} 點差={spread:.5f}")
    return q
```

### 2) 僅在點差較小時交易

進場前呼叫此檢查——點差異常擴大時（新聞時段、流動性較低的時段）略過進場。

```python
async def spread_ok(account, symbol: str, max_spread: float) -> bool:
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    if spread > max_spread:
        print(f"{symbol}: 點差 {spread:.5f} > {max_spread:.5f} — 略過進場")
        return False
    return True

# 用法：if await spread_ok(account, "EURUSD", 0.00020): ...
```

### 3) 目前價格位於今日區間的什麼位置？

計算目前中間價在交易時段最高價／最低價之間的位置（0% = 最低價，100% = 最高價）。

```python
async def range_position(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    mid = (q.bid + q.ask) / 2
    span = q.high - q.low
    pct = (mid - q.low) / span * 100 if span > 0 else 0.0
    print(f"{symbol}: 中間價={mid:.5f}，區間=[{q.low:.5f}, {q.high:.5f}] -> 位於區間的 {pct:.0f}%")
    return pct
```

---

## ⚠️ 常見問題

* **這是快照，不是串流。** 報價是呼叫當下的價格；不要用緊密迴圈輪詢——即時更新請用 [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md)。
* **點差的單位是價格。** 跨商品比較前，請先依各商品的 pip 大小換算成 pip（見 [symbol_params_many](symbol_params_many.md)）。
* **尚未選取的商品。** 部分經紀商在商品尚未加入 Market Watch 時，會傳回錯誤或空白價格。

---

## 🧪 測試建議

* **正常情況。** `ask >= bid`，且兩者皆為正數；交易時段內大致滿足 `low <= bid <= high`。
* **未知商品。** 無效名稱應拋出 `ApiExceptionMT4`，不會直接傳回零值。
* **點差門檻。** `spread_ok()` 在 `max_spread` 很小時傳回 False，門檻夠寬時傳回 True。

---

## 📚 另請參閱

* [多筆報價](quote_many.md)
* [報價歷史（OHLC）](quote_history.md)
* [商品 Tick 串流](../5. Streaming_Methods/on_symbol_tick.md)

* **返回：** [商品與報價 — 總覽](Symbols_Quotes.Overview.md) · [MT4Account — 總覽](../MT4Account.Master.Overview.md)
