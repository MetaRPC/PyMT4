# 未結訂單 Ticket 列表

> 僅傳回目前未結訂單的 ticket 編號——輪詢「目前有哪些未結訂單」的最輕量方式。

**API 資訊：**

* **低階 API：** `MT4Account.opened_orders_tickets(...)` （定義於 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服務：** `mt4_term_api.AccountHelper`
* **RPC：** `OpenedOrdersTickets(OpenedOrdersTicketsRequest) -> OpenedOrdersTicketsReply`
* **Payload：** `OpenedOrdersTicketsData`

## 💬 核心要點

* **功能。** 傳回未結訂單 ticket 編號的簡單列表——不含價格或利潤，只有 ID。
* **用途。** 以最小 payload 高頻檢查「是否有未結訂單 / 列表是否變化」。
* **使用時機。** 用於輪詢迴圈。需要訂單詳情時，呼叫 [opened_orders](opened_orders.md)。

---

## 🎯 用途

* payload 最小——僅傳回 ticket ID
* 適合在緊密迴圈中頻繁呼叫
* 與 [opened_orders](opened_orders.md) 搭配，僅在訂單發生變化時取得詳情

---

## 方法簽章

```python
async def opened_orders_tickets(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**請求訊息：**

```protobuf
message OpenedOrdersTicketsRequest {
}
```

**Payload 訊息：**

```protobuf
message OpenedOrdersTicketsData {
  repeated int32 tickets = 1;   // 未結訂單 ticket（市價單 + 掛單）
}
```

---

## 🔽 輸入

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `deadline` | datetime，可選 | gRPC 呼叫的絕對 UTC 截止時間。 |
| `cancellation_event` | asyncio.Event，可選 | 設定後中止請求。 |

---

## ⬆️ 輸出 — `OpenedOrdersTicketsData`

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `tickets` | `list[int]` | 所有未結訂單的 ticket 編號（市價單 + 掛單） |

---

## 🧩 注意事項與提示

* **統一列表。** 不同於串流方法 [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md)（它會區分持倉與掛單），此方法傳回的 `tickets` 列表同時包含兩者。
* **用 set 做差集。** 將列表轉換為 `set`，與上次輪詢結果比較，即可發現新開或已平倉的訂單。
* **僅在變化時取得詳情。** 輪詢此方法；當 set 發生變化時，再呼叫一次 [opened_orders](opened_orders.md) 取得詳情，比每個 tick 都拉取完整詳情輕量得多。

---

## 🔗 使用範例

### 1）是否有未結訂單？

用一行程式碼檢查是否有未結訂單以及目前敞口。

```python
async def has_open_orders(account) -> bool:
    data = await account.opened_orders_tickets()
    return len(data.tickets) > 0
```

### 2）偵測兩次輪詢之間新開或平倉的訂單

比較兩次快照，僅在未結訂單集合變化時作出回應。

```python
import asyncio

async def watch_changes(account, interval: float = 1.0):
    prev = set()
    while True:
        now = set((await account.opened_orders_tickets()).tickets)
        opened, closed = now - prev, prev - now
        if opened:
            print("新開訂單：", sorted(opened))
        if closed:
            print("已平倉訂單：", sorted(closed))
        prev = now
        await asyncio.sleep(interval)
```

### 3）輕量輪詢，變化時取得詳情

僅在 ticket 集合確實發生變化時，才取得完整訂單詳情。

```python
async def refresh_on_change(account, prev_tickets: set[int]):
    now = set((await account.opened_orders_tickets()).tickets)
    if now != prev_tickets:
        details = await account.opened_orders()     # 僅在需要時呼叫一次取得詳情
        print(f"目前有 {len(details.order_infos)} 個未結訂單")
        return now, details
    return now, None
```

---

## ⚠️ 常見問題

* **僅包含 ID。** 這裡沒有價格、SL/TP 或利潤資訊，不要只根據此呼叫結果作風險判斷。
* **市價單與掛單混在一起。** 列表不會指出哪些 ticket 已成交、哪些仍在等待；請呼叫 [opened_orders](opened_orders.md) 查看。
* **沒有未結訂單時列表為空。** 無未結訂單 → 傳回空 `tickets` 列表。

---

## 🧪 測試建議

* **沒有未結訂單時。** `tickets` 為空。
* **開立訂單後。** 新 ticket 會出現在 `tickets` 中，並與 [order_send](../4. Trading_Operations/order_send.md) 傳回的 ticket 一致。
* **差集邏輯。** 在兩次輪詢之間開立再平掉一個訂單，確認變化偵測器分別報告一次新開與一次平倉。

---

## 📚 另請參閱

* [未結訂單](opened_orders.md)
* [訂單歷史](orders_history.md)
* [未結訂單 Ticket 串流](../5. Streaming_Methods/on_opened_orders_tickets.md)

* **傳回：** [訂單與歷史記錄 — 概覽](Orders_History.Overview.md) · [MT4Account — 總覽](../MT4Account.Master.Overview.md)
