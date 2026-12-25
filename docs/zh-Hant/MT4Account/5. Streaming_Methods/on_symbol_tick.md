# 商品 Tick 串流

> 即時非同步串流，持續推送一個或多個商品的 tick（bid/ask）更新。

**API 資訊：**

* **低階 API：** `MT4Account.on_symbol_tick(...)`（定義於 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服務：** `mt4_term_api.SubscriptionService`
* **RPC：** `OnSymbolTick(OnSymbolTickRequest) -> stream of OnSymbolTickReply`
* **Payload：** `OnSymbolTickData`

## 💬 核心要點

* **這是什麼。** 非同步產生器；已訂閱商品的價格每次變動時，都會產出一筆 tick。
* **為何需要。** 即時回應價格變化，不必輪詢 [quote](../3. Symbols_Quotes/quote.md)。
* **何時使用。** 即時策略、儀表板、價差／價格監控。請一律以 `cancellation_event` 控制。

---

## 🎯 用途

* 各商品的即時 bid/ask
* 在同一串流中訂閱多個商品
* 透過 cancellation event 正常停止

---

## 方法簽章

```python
async def on_symbol_tick(
    self,
    symbols: list[str],
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**請求訊息：**

```protobuf
message OnSymbolTickRequest {
  repeated string symbol_names = 1;
}
```

**Payload 訊息：**

```protobuf
message OnSymbolTickData {
  OnSymbolMqlTickInfo symbol_tick = 1;
  string terminal_instance_guid_id = 2;
}

message OnSymbolMqlTickInfo {
  Timestamp time = 1;
  Timestamp time_utc = 2;
  double bid = 3;
  double ask = 4;
  double last = 5;
  uint64 volume = 6;
  int64 time_msc = 7;
  int64 time_msc_utc = 8;
  string symbol = 9;
}
```

---

## 🔽 輸入

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `symbols` | `list[str]` | 要訂閱的商品。 |
| `cancellation_event` | asyncio.Event，選用 | 設定後停止串流。 |

---

## ⬆️ 輸出 — `OnSymbolTickData` 的非同步產生器

每筆項目含有 `symbol_tick`（`OnSymbolMqlTickInfo`）：

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `symbol` | `str` | 商品 |
| `bid` / `ask` | `float` | 目前 bid / ask |
| `last` | `float` | 最新成交價（若有提供） |
| `volume` | `int` | Tick 成交量 |
| `time` / `time_utc` | `datetime` | Tick 時間（伺服器／UTC） |

---

## 🧩 注意事項與提示

* **以 `async for` 取用。** 每次迭代是某個已訂閱商品的一筆 tick — 請檢查 `tick.symbol` 以區分商品。
* **一律傳入 `cancellation_event`**，並呼叫 `.set()` 以正常停止；否則串流（及其重連迴圈）會持續執行 — 請參閱 [gRPC 串流管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)。
* **自動重連。** 暫時性的 gRPC 中斷會在底層重試；重連後 `async for` 會繼續產出資料。
* **休市時沒有 tick。** 週末／假日串流會保持開啟但不產出資料 — 請設定逾時，避免永遠阻塞。
* **只需讀取一次價格時** 使用 [quote](../3. Symbols_Quotes/quote.md)；一次查詢多個商品時使用 [quote_many](../3. Symbols_Quotes/quote_many.md)。

---

## 🔗 使用範例

### 1) 串流 N 筆 tick 後停止

```python
import asyncio

async def first_ticks(account, symbol="EURUSD", n=5):
    cancel = asyncio.Event()
    count = 0
    async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
        t = td.symbol_tick
        print(f"{t.symbol}: bid={t.bid:.5f} ask={t.ask:.5f}")
        count += 1
        if count >= n:
            cancel.set()
            break
```

### 2) 保存每個商品的最新價格

維護一份即時快照 dict，供程式其他部分讀取。

```python
import asyncio

async def live_prices(account, symbols, stop: asyncio.Event):
    latest = {}
    cancel = asyncio.Event()
    async def pump():
        async for td in account.on_symbol_tick(symbols, cancellation_event=cancel):
            t = td.symbol_tick
            latest[t.symbol] = (t.bid, t.ask)
    task = asyncio.create_task(pump())
    await stop.wait()          # 持續執行，直到呼叫端發出停止訊號
    cancel.set()
    await asyncio.sleep(0.3)
    task.cancel()
    return latest
```

### 3) 到達目標價時發出提醒

一旦觸及目標價，立即停止串流。

```python
import asyncio

async def wait_for_price(account, symbol, target, above=True, timeout=60):
    cancel = asyncio.Event()
    async def watch():
        async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
            bid = td.symbol_tick.bid
            if (above and bid >= target) or (not above and bid <= target):
                print(f"{symbol} 已觸及 {target}（bid={bid:.5f}）")
                cancel.set()
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

---

## ⚠️ 常見問題

* **未取消會造成洩漏。** 若沒有設定你所建立的 `cancellation_event`，串流及其重連迴圈會永遠執行。
* **行情安靜時可能一直等待。** 休市時不會產出 tick — 請以 `asyncio.wait_for`/`asyncio.timeout` 包住取用邏輯。
* **每筆 tick 的處理必須夠快。** 在迴圈內做繁重處理會讓串流積壓 — 請交給 queue/task。
* **區分商品。** 訂閱多個商品時，一律依 `tick.symbol` 分支處理。

---

## 🧪 測試建議

* **市場開盤。** 訂閱流動性佳的商品後，應在一秒內收到 tick；且 `ask >= bid`。
* **正常停止。** 呼叫 `cancellation_event.set()` 後，`async for` 應迅速結束且不遺留 task。
* **逾時路徑。** 休市時，`wait_for(..., timeout=5)` 應傳回或拋出例外，而不是一直掛起。

---

## 📚 另請參閱

* [報價](../3. Symbols_Quotes/quote.md)
* [交易事件串流](on_trade.md)
* [gRPC 串流管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **回到：** [串流方法 — 總覽](Streaming_Methods.Overview.md) · [MT4Account — 總覽](../MT4Account.Master.Overview.md)
