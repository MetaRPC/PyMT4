# 交易事件串流

> 即時非同步串流，用於接收交易事件 — 訂單開立、更新與移除。

**API 資訊：**

* **低階 API：** `MT4Account.on_trade(...)`（定義於 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服務：** `mt4_term_api.SubscriptionService`
* **RPC：** `OnTrade(OnTradeRequest) -> stream of OnTradeReply`
* **Payload：** `OnTradeData`

## 💬 核心要點

* **這是什麼。** 非同步產生器；訂單生命週期每次變化時都會觸發 — 新建、修改、平倉／移除。
* **為何需要。** 立即回應訂單活動（監控、跟單機器人、儀表板），不必輪詢。
* **何時使用。** 任何圍繞訂單的事件驅動邏輯。請以 `cancellation_event` 控制。

---

## 🎯 用途

* 新建／更新／移除的訂單事件
* 各訂單的操作類型（`SUB_OP_*`）
* 事件群組類型（盈虧更新或訂單更新）
* 每個事件附帶帳戶快照

---

## 方法簽章

```python
async def on_trade(
    self,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**請求訊息：**

```protobuf
message OnTradeRequest {}
```

**Payload 訊息：**

```protobuf
message OnTradeData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  OnTadeEventData event_data = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnTadeEventData {
  repeated OnTradeOrderInfo new_orders = 1;
  repeated OnTradeUpdatedOrderInfo updated_orders = 2;   // 每項含 previous / current
  repeated OnTradeOrderInfo removed_orders = 3;
  repeated OnTradeOrderInfo new_history_orders = 4;
}

message OnTradeOrderInfo {
  int32 ticket = 2;
  double lots = 7;
  double open_price = 9;
  double order_profit = 11;
  double stop_loss = 12;
  string symbol = 14;
  double take_profit = 15;
  SUB_ORDER_OPERATION_TYPE type = 16;
  // ... index, is_history, comment, commission, magic_number, open_time, swap, close_price, close_time, account_login
}
```

---

## 🔽 輸入

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `cancellation_event` | asyncio.Event，選用 | 設定後停止串流。 |

---

## ⬆️ 輸出 — `OnTradeData` 的非同步產生器

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | 事件群組（盈虧更新或訂單更新） |
| `event_data.new_orders` | `list[OnTradeOrderInfo]` | 新開立／新掛出的訂單 |
| `event_data.updated_orders` | `list[OnTradeUpdatedOrderInfo]` | 已變更的訂單（`.previous` / `.current`） |
| `event_data.removed_orders` | `list[OnTradeOrderInfo]` | 已平倉／已刪除的訂單 |
| `event_data.new_history_orders` | `list[OnTradeOrderInfo]` | 已轉入歷史紀錄的訂單 |

每個 `OnTradeOrderInfo` 含有 `ticket`、`symbol`、`lots`、`open_price`、`stop_loss`、`take_profit`、`order_profit`，以及 `type`（`SUB_ORDER_OPERATION_TYPE`）。

---

## 🧱 相關 enum（來自 proto）

### `MT4_SUB_ENUM_EVENT_GROUP_TYPE` — 欄位 `type`

| 常數 | 值 | 含義 |
|----------|-------|---------|
| `OrderProfit` | 0 | 盈虧更新群組 |
| `OrderUpdate` | 1 | 訂單生命週期變化 |

### `SUB_ORDER_OPERATION_TYPE` — 訂單 `type`

| 常數 | 值 | 含義 |
|----------|-------|---------|
| `SUB_OP_BUY` | 0 | 市價買入 |
| `SUB_OP_SELL` | 1 | 市價賣出 |
| `SUB_OP_BUYLIMIT` | 2 | 買入限價 |
| `SUB_OP_SELLLIMIT` | 3 | 賣出限價 |
| `SUB_OP_BUYSTOP` | 4 | 買入停損 |
| `SUB_OP_SELLSTOP` | 5 | 賣出停損 |

> 透過 `subscriptions_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY` 與
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderUpdate` 存取。

---

## 🧩 注意事項與提示

* **每個事件分成四類。** `event_data` 將變化分為 `new_orders`、`updated_orders`、`removed_orders`、`new_history_orders` — 請走訪你關心的清單。
* **更新事件含變更前後資料。** 每個 `updated_orders` 項目都有 `.previous` 與 `.current`（皆為 `OnTradeOrderInfo`）— 比較二者即可看出實際變更內容（例如 SL/TP）。
* **訂單操作 enum 與交易方法不同。** 串流使用 `SUB_OP_*`（`SUB_ORDER_OPERATION_TYPE`），而 [order_send](../4. Trading_Operations/order_send.md) 使用 `OC_OP_*` — 操作相同，enum 不同。
* **一律傳入 `cancellation_event`**，並呼叫 `.set()` 以停止 — 請參閱 [gRPC 串流管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)。
* **沒有交易活動就沒有事件。** 若沒有成交，就不會產出任何資料 — 預期行情安靜時請設定逾時。

---

## 🔗 使用範例

### 1) 記錄新訂單

```python
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub

LABEL = {
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY: "BUY",   sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL: "SELL",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYLIMIT: "BUY LIMIT",  sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLLIMIT: "SELL LIMIT",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYSTOP: "BUY STOP",    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLSTOP: "SELL STOP",
}

async def log_new_orders(account):
    async for ev in account.on_trade():
        for o in ev.event_data.new_orders:
            print(f"[新建] {LABEL.get(o.type,'?')} #{o.ticket} {o.symbol} @ {o.open_price:.5f}")
```

### 2) 監控 SL/TP 變化

使用 `previous`/`current` 配對，準確回報實際變動的值。

```python
async def watch_modifications(account):
    async for ev in account.on_trade():
        for upd in ev.event_data.updated_orders:
            cur, prev = upd.current, upd.previous
            if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                print(f"[修改] #{cur.ticket} {cur.symbol} "
                      f"SL {prev.stop_loss:.5f}->{cur.stop_loss:.5f} "
                      f"TP {prev.take_profit:.5f}->{cur.take_profit:.5f}")
```

### 3) 任何平倉時觸發 callback

```python
import asyncio

async def on_close(account, callback, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_trade(cancellation_event=cancel):
            for o in ev.event_data.removed_orders:
                callback(o)
    task = asyncio.create_task(pump())
    await stop.wait()
    cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

---

## ⚠️ 常見問題

* **enum 用錯。** 此處的訂單操作是 `SUB_OP_*`，不是 `OC_OP_*` — 混用會在無提示下對不上。
* **未取消會造成洩漏。** 一律以你呼叫 `.set()` 的 `cancellation_event` 停止串流。
* **安靜時段。** 沒有交易活動 → 沒有事件；不要永遠阻塞，請設定逾時。
* **更新需要比較前後值。** 比較 `previous` 與 `current`，不要自行假設變更內容。

---

## 🧪 測試建議

* **市場開盤。** 訂閱期間開立再平掉一筆 0.01 訂單 — 應先出現在 `new_orders`，再出現在 `removed_orders`。
* **修改訂單。** 變更訂單的 SL，並確認它出現在 `updated_orders`，且 `previous`/`current` 不同。
* **正常停止。** `cancellation_event.set()` 會結束 `async for`，且不遺留 task。

---

## 📚 另請參閱

* [商品 Tick 串流](on_symbol_tick.md)
* [未平倉訂單盈虧串流](on_opened_orders_profit.md)
* [送出訂單](../4. Trading_Operations/order_send.md)
* [gRPC 串流管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **回到：** [串流方法 — 總覽](Streaming_Methods.Overview.md) · [MT4Account — 總覽](../MT4Account.Master.Overview.md)
