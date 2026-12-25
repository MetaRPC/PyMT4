# 未平倉訂單 Ticket 串流

> 定期串流目前未平倉的 ticket 清單 — 持倉與掛單。

**API 資訊：**

* **低階 API：** `MT4Account.on_opened_orders_tickets(...)`（定義於 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服務：** `mt4_term_api.SubscriptionService`
* **RPC：** `OnOpenedOrdersTickets(OnOpenedOrdersTicketsRequest) -> stream of OnOpenedOrdersTicketsReply`
* **Payload：** `OnOpenedOrdersTicketsData`

## 💬 核心要點

* **這是什麼。** 輕量心跳：每隔 `pull_interval_milliseconds` 產出目前未平倉持倉與掛單的 ticket 清單。
* **為何需要。** 以較低成本監控「目前有哪些未平倉」，不必拉取完整訂單詳情。
* **何時使用。** 偵測變化與確認存活。需要完整詳情時，在發生變化後再呼叫 [opened_orders](../2. Orders_History/opened_orders.md)。

---

## 🎯 用途

* 分開取得持倉與掛單的 ticket 清單
* 伺服器端取樣間隔
* 供監控迴圈使用的精簡 payload

---

## 方法簽章

```python
async def on_opened_orders_tickets(
    self,
    pull_interval_milliseconds: int = 500,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**請求訊息：**

```protobuf
message OnOpenedOrdersTicketsRequest {
  int32 pull_interval_milliseconds = 1;
}
```

**Payload 訊息：**

```protobuf
message OnOpenedOrdersTicketsData {
  repeated int32 position_tickets = 1;
  repeated int32 pending_order_tickets = 2;
  Timestamp server_time = 3;
  Timestamp server_time_utc = 4;
  string terminal_instance_guid_id = 5;
}
```

---

## 🔽 輸入

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `pull_interval_milliseconds` | `int` | 伺服器取樣 ticket 清單的頻率。預設 500。 |
| `cancellation_event` | asyncio.Event，選用 | 設定後停止串流。 |

---

## ⬆️ 輸出 — `OnOpenedOrdersTicketsData` 的非同步產生器

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `position_tickets` | `list[int]` | 未平倉持倉（市價單）的 ticket |
| `pending_order_tickets` | `list[int]` | 掛單 ticket |
| `server_time` / `server_time_utc` | `datetime` | 取樣時間（伺服器／UTC） |

---

## 🧩 注意事項與提示

* **此處持倉與掛單分開傳回** — 與一次性的 [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md) 不同，後者傳回單一扁平清單。
* **調整 `pull_interval_milliseconds`。** 500 ms 反應較快；對慢速策略可調高（例如 2000）以減少頻繁更新。
* **變化時再取得詳情。** ticket 集合變化時呼叫一次 [opened_orders](../2. Orders_History/opened_orders.md) — 不要用串流持續取得完整詳情。
* **一律傳入 `cancellation_event`**，並呼叫 `.set()` 以停止 — 請參閱 [gRPC 串流管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)。
* **休市時此心跳仍會運作**（它取樣的是目前狀態，不是 tick）。

---

## 🔗 使用範例

### 1) 未平倉 ticket 的心跳

```python
async def heartbeat(account):
    async for ev in account.on_opened_orders_tickets(pull_interval_milliseconds=1000):
        print(f"持倉={list(ev.position_tickets)} 掛單={list(ev.pending_order_tickets)}")
```

### 2) 偵測持倉開立／平倉

比較連續兩次取樣，只在變化時處理。

```python
import asyncio

async def watch_positions(account, stop: asyncio.Event):
    prev = set()
    cancel = asyncio.Event()
    async def pump():
        nonlocal prev
        async for ev in account.on_opened_orders_tickets(cancellation_event=cancel):
            now = set(ev.position_tickets)
            if now != prev:
                print("開立：", now - prev, "平倉：", prev - now)
                prev = now
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 3) 出現掛單時作出反應

```python
import asyncio

async def wait_for_pending(account, timeout=30):
    cancel = asyncio.Event()
    async def watch():
        async for ev in account.on_opened_orders_tickets(cancellation_event=cancel):
            if ev.pending_order_tickets:
                return list(ev.pending_order_tickets)
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return []
```

---

## ⚠️ 常見問題

* **只有 ID。** 此處沒有價格／盈虧 — 需要詳情時請呼叫 [opened_orders](../2. Orders_History/opened_orders.md)。
* **未取消會造成洩漏。** 以你呼叫 `.set()` 的 `cancellation_event` 停止。
* **間隔需要取捨。** `pull_interval_milliseconds` 太小會過於頻繁，太大則延遲 — 請依需求調整。

---

## 🧪 測試建議

* **既有訂單。** 有未平倉訂單時，`position_tickets` 應與一次性的 [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md) 相符。
* **偵測變化。** 開立再平掉一筆訂單，並確認差異偵測分別回報一次開立、一次平倉。
* **正常停止。** `cancellation_event.set()` 會結束迴圈，且不遺留 task。

---

## 📚 另請參閱

* [未平倉訂單 Ticket](../2. Orders_History/opened_orders_tickets.md)
* [未平倉訂單盈虧串流](on_opened_orders_profit.md)
* [gRPC 串流管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **回到：** [串流方法 — 總覽](Streaming_Methods.Overview.md) · [MT4Account — 總覽](../MT4Account.Master.Overview.md)
