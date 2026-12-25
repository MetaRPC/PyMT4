# 未平倉訂單盈虧串流

> 依計時器推送未平倉訂單的即時損益 — 並附帳戶快照。

**API 資訊：**

* **低階 API：** `MT4Account.on_opened_orders_profit(...)`（定義於 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服務：** `mt4_term_api.SubscriptionService`
* **RPC：** `OnOpenedOrdersProfit(OnOpenedOrdersProfitRequest) -> stream of OnOpenedOrdersProfitReply`
* **Payload：** `OnOpenedOrdersProfitData`

## 💬 核心要點

* **這是什麼。** 每隔 `timer_period_milliseconds` 產出每筆未平倉訂單目前的浮動損益。
* **為何需要。** 不必輪詢即可取得即時浮動損益 — 適用於風險儀表板、移動停損／出場邏輯。
* **何時使用。** 即時監控損益與自動執行獲利目標。請以 `cancellation_event` 控制。

---

## 🎯 用途

* 各訂單的即時盈虧
* 控制推送間隔
* 每次更新附帶帳戶快照

---

## 方法簽章

```python
async def on_opened_orders_profit(
    self,
    timer_period_milliseconds: int = 1000,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**請求訊息：**

```protobuf
message OnOpenedOrdersProfitRequest {
  int32 timer_period_milliseconds = 1;
}
```

**Payload 訊息：**

```protobuf
message OnOpenedOrdersProfitData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  repeated OnOpenedOrdersProfitOrderInfo opened_orders_with_profit_updated = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnOpenedOrdersProfitOrderInfo {
  int32 ticket = 2;
  double lots = 6;
  double open_price = 8;
  double order_profit = 10;
  double stop_loss = 11;
  string symbol = 13;
  double take_profit = 14;
  SUB_ORDER_OPERATION_TYPE type = 15;
  // ... index, comment, commission, expiration, magic_number, open_time, swap
}
```

---

## 🔽 輸入

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `timer_period_milliseconds` | `int` | 更新推送頻率。預設 1000。 |
| `cancellation_event` | asyncio.Event，選用 | 設定後停止串流。 |

---

## ⬆️ 輸出 — `OnOpenedOrdersProfitData` 的非同步產生器

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | 事件群組 |
| `opened_orders_with_profit_updated` | `list[OnOpenedOrdersProfitOrderInfo]` | 含即時損益的未平倉訂單 |

每個 `OnOpenedOrdersProfitOrderInfo` 含有 `ticket`、`symbol`、`order_profit`、`lots`、`open_price`、`stop_loss`、`take_profit`，以及 `type`（`SUB_ORDER_OPERATION_TYPE`）。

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
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderProfit` 存取。

---

## 🧩 注意事項與提示

* **盈虧欄位是 `order_profit`**（不是 `profit`）。
* **由計時器驅動。** 更新依 `timer_period_milliseconds` 到達，與 tick 無關 — 因此即使價格沒變，仍會收到損益更新。
* **訂單操作 enum 與 [on_trade](on_trade.md) 相同。** 訂單 `type` 使用 `SUB_ORDER_OPERATION_TYPE`（`SUB_OP_*`）。
* **休市時仍可運作**（它會依計時器重新評估目前訂單），但沒有價格變化時損益不會變動。
* **一律傳入 `cancellation_event`**，並呼叫 `.set()` 以停止 — 請參閱 [gRPC 串流管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)。

---

## 🔗 使用範例

### 1) 各訂單的即時損益

```python
async def live_pnl(account):
    async for ev in account.on_opened_orders_profit():
        for o in ev.opened_orders_with_profit_updated:
            print(f"#{o.ticket} {o.symbol} {o.order_profit:+.2f}")
```

### 2) 總浮動虧損超過限額時提醒

當彙總浮動損益突破限額時停止並發出提醒。

```python
import asyncio

async def floating_guard(account, max_loss: float = -100.0):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(timer_period_milliseconds=2000,
                                                    cancellation_event=cancel):
        total = sum(o.order_profit for o in ev.opened_orders_with_profit_updated)
        print(f"浮動損益：{total:+.2f}")
        if total <= max_loss:
            print(f"[警示] 浮動損益 {total:.2f} <= {max_loss} — 請降低風險！")
            cancel.set()
            break
```

### 3) 達到獲利目標時平倉

監看串流，並在該 ticket 的盈虧達到目標後平倉。

```python
import asyncio

async def take_profit_at(account, ticket: int, target: float):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(cancellation_event=cancel):
        for o in ev.opened_orders_with_profit_updated:
            if o.ticket == ticket and o.order_profit >= target:
                await account.order_close_delete(order_ticket=ticket)
                print(f"#{ticket} 已觸及 {target:.2f} -> 已平倉")
                cancel.set()
                return
```

---

## ⚠️ 常見問題

* **欄位是 `order_profit`。** 不是 `profit` — 這是常見的 `AttributeError`。
* **未取消會造成洩漏。** 以你呼叫 `.set()` 的 `cancellation_event` 停止。
* **在迴圈內執行動作。** 可以在串流中平倉／修改，但每次處理應保持輕量。
* **帳戶沒有未平倉訂單。** 沒有未平倉時，`opened_orders_with_profit_updated` 為空。

---

## 🧪 測試建議

* **有未平倉訂單時。** 每次更新都會列出未平倉 ticket；`order_profit` 會隨價格變動。
* **總額。** `order_profit` 加總應大致符合 [account_summary](../1. Account_Information/account_summary.md) 的 `equity − balance`。
* **正常停止。** `cancellation_event.set()` 會結束迴圈，且不遺留 task。

---

## 📚 另請參閱

* [未平倉訂單 Ticket 串流](on_opened_orders_tickets.md)
* [交易事件串流](on_trade.md)
* [帳戶摘要](../1. Account_Information/account_summary.md)
* [gRPC 串流管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **回到：** [串流方法 — 總覽](Streaming_Methods.Overview.md) · [MT4Account — 總覽](../MT4Account.Master.Overview.md)
