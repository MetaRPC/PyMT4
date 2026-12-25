# 未決済注文ticketストリーム

> 未決済ポジションと指値注文のticket一覧を定期的に受け取るストリームです。

**API 情報：**

* **low-level API：** `MT4Account.on_opened_orders_tickets(...)` (defined in `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersTickets(OnOpenedOrdersTicketsRequest) -> stream of OnOpenedOrdersTicketsReply`
* **Payload:** `OnOpenedOrdersTicketsData`

## 💬 要点

* **概要：** 軽量なheartbeatです。`pull_interval_milliseconds`ごとに、未決済ポジションと指値注文のticket一覧を返します。
* **利用する理由：** 注文の詳細全体を取得せずに、現在何がopenかを軽量に監視できます。
* **利用する場面：** 状態変化の検知や稼働確認に使います。変化を検知したら[opened_orders](../2. Orders_History/opened_orders.md)で詳細を取得してください。

---

## 🎯 用途

* ポジションと指値注文のticket一覧を分けて取得
* server側の取得間隔を設定
* 監視loopに適した最小限のpayload

---

## メソッドの形式

```python
async def on_opened_orders_tickets(
    self,
    pull_interval_milliseconds: int = 500,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message：**

```protobuf
message OnOpenedOrdersTicketsRequest {
  int32 pull_interval_milliseconds = 1;
}
```

**Payload message：**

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

## 🔽 入力

| 引数 | 型 | 説明 |
|-----------|------|-------------|
| `pull_interval_milliseconds` | `int` | serverからticket一覧を取得する間隔（ミリ秒）。既定値は500です。 |
| `cancellation_event` | asyncio.Event, optional | このeventをsetするとストリームを停止します。 |

---

## ⬆️ 出力 — `OnOpenedOrdersTicketsData`を返す非同期ジェネレーター

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `position_tickets` | `list[int]` | 未決済ポジション（成行注文）のticket一覧 |
| `pending_order_tickets` | `list[int]` | 指値注文のticket一覧 |
| `server_time` / `server_time_utc` | `datetime` | 取得時刻（server時刻／UTC） |

---

## 🧩 補足とヒント

* **ここではポジションと指値注文が分かれています。** 1回だけ取得する[opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md)は1つの一覧を返します。
* **`pull_interval_milliseconds`を調整してください。** 500 msは応答性が高く、処理頻度を下げたい場合は2000などに増やします。
* **一覧に変化があったときだけ詳細を取得します。** ticket一覧が変わったら[opened_orders](../2. Orders_History/opened_orders.md)を1回呼び出してください。詳細全体をstreamする必要はありません。
* **必ず`cancellation_event` を渡し、停止時に`.set()` してください。** [gRPCストリーム管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)を参照してください。
* **このheartbeatは市場が閉じていても動作します。** tickではなく現在の状態を取得します。

---

## 🔗 使用例

### 1）未決済ticketのheartbeat

```python
async def heartbeat(account):
    async for ev in account.on_opened_orders_tickets(pull_interval_milliseconds=1000):
        print(f"成行注文={list(ev.position_tickets)} 指値注文={list(ev.pending_order_tickets)}")
```

### 2）ポジションの新規作成／決済を検知

連続する取得結果を比較し、変化があった場合だけ処理します。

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
                print("新規:", now - prev, "決済:", prev - now)
                prev = now
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 3）指値注文が現れたら処理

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

## ⚠️ 注意点

* **IDのみです。** 価格や損益は含まれません。詳細は[opened_orders](../2. Orders_History/opened_orders.md)で取得してください。
* **停止処理をしないとストリームが動き続けます。** `cancellation_event`に`.set()`してストリームを停止してください。
* **intervalの調整：** `pull_interval_milliseconds`が短すぎると通知が多く、長すぎると検知が遅れます。用途に合わせて設定してください。

---

## 🧪 確認項目

* **既存注文：** 未決済注文がある場合、`position_tickets`が1回取得の[opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md)と一致すること。
* **変化の検知：** 注文を発注してから決済し、差分に新規作成と決済がそれぞれ1回ずつ現れること。
* **正常停止：** `cancellation_event.set()`でloopが終了し、taskが残らないこと。

---

## 📚 関連項目

* [未決済注文ticket](../2. Orders_History/opened_orders_tickets.md)
* [未決済注文損益ストリーム](on_opened_orders_profit.md)
* [gRPCストリーム管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **戻る：** [ストリーミングメソッド — 概要](Streaming_Methods.Overview.md) · [MT4Account — 全体概要](../MT4Account.Master.Overview.md)
