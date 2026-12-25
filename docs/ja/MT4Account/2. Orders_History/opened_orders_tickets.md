# 未決済注文の ticket

> 現在の未決済注文の ticket 番号だけを取得します。注文の有無や変化を、少ない data 量で確認できます。

**API 情報：**

* **low-level API：** `MT4Account.opened_orders_tickets(...)`（定義元：`package/MetaRpcMT4/mt4_account.py`）
* **gRPC service:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrdersTickets(OpenedOrdersTicketsRequest) -> OpenedOrdersTicketsReply`
* **Payload:** `OpenedOrdersTicketsData`

## 💬 要点

* **概要：** 未決済注文の ticket 番号だけを並べた list です。price や profit は含まず、ID のみを返します。
* **利点：** 注文の有無や変化を高頻度で確認するときに、payload を小さく抑えられます。
* **用途：** polling loop で注文の変化を監視します。詳細が必要になったときだけ [opened_orders](opened_orders.md) を呼び出してください。

---

## 🎯 目的

* payload を最小化 — ticket ID のみ
* 高頻度 loop でも低コストで call
* [opened_orders](opened_orders.md) と組み合わせ、変更があった場合にだけ詳細を取得

---

## method の形式

```python
async def opened_orders_tickets(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message：**

```protobuf
message OpenedOrdersTicketsRequest {
}
```

**Payload message：**

```protobuf
message OpenedOrdersTicketsData {
  repeated int32 tickets = 1;   // 未決済注文の ticket（成行 + pending）
}
```

---

## 🔽 入力

| 引数 | 型 | 説明 |
|-----------|------|-------------|
| `deadline` | datetime, optional | gRPC call の UTC 絶対 deadline。 |
| `cancellation_event` | asyncio.Event, optional | set すると request をキャンセルします。 |

---

## ⬆️ 出力 — `OpenedOrdersTicketsData`

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `tickets` | `list[int]` | すべての未決済注文（成行 + pending）の ticket 番号 |

---

## 🧩 補足とヒント

* **単一の list を返します。** position と pending を分ける streaming 版 [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) と異なり、両方を1つの `tickets` list にまとめます。
* **set で差分を取れます。** `set` に変換して前回の polling 結果と比較すると、新規 / 決済注文を検出できます。
* **変更時だけ詳細を取得します。** この method を polling し、set に変更があれば [opened_orders](opened_orders.md) を1回呼びます。毎 tick 詳細を取得するより低コストです。

---

## 🔗 使用例

### 1）未決済注文があるか

接続状態と exposure を簡潔に確認します。

```python
async def has_open_orders(account) -> bool:
    data = await account.opened_orders_tickets()
    return len(data.tickets) > 0
```

### 2）polling 間の新規 / 決済注文を検出

2つの snapshot の差分を取り、未決済注文に変更があった場合だけ処理します。

```python
import asyncio

async def watch_changes(account, interval: float = 1.0):
    prev = set()
    while True:
        now = set((await account.opened_orders_tickets()).tickets)
        opened, closed = now - prev, prev - now
        if opened:
            print("新規:", sorted(opened))
        if closed:
            print("決済:", sorted(closed))
        prev = now
        await asyncio.sleep(interval)
```

### 3）低コストで polling し、変更時に詳細を取得

ticket set が変わった場合に限り、注文の詳細を取得します。

```python
async def refresh_on_change(account, prev_tickets: set[int]):
    now = set((await account.opened_orders_tickets()).tickets)
    if now != prev_tickets:
        details = await account.opened_orders()     # 必要なときだけ詳細を1回取得
        print(f"未決済注文数: {len(details.order_infos)}")
        return now, details
    return now, None
```

---

## ⚠️ 注意点

* **ID のみです。** price、SL/TP、profit は含まれません。この call だけで risk 判断をしないでください。
* **成行と pending が混在します。** ticket が約定済みか待機中かは分かりません。確認には [opened_orders](opened_orders.md) を使います。
* **未決済注文がない場合は空です。** 注文がなければ `tickets` list は空になります。

---

## 🧪 確認項目

* **未決済注文がない口座。** `tickets` が空であること。
* **注文開始後。** 新しい ticket が `tickets` に現れ、[order_send](../4. Trading_Operations/order_send.md) が返した ticket と一致すること。
* **差分処理。** 2回の polling の間に注文を開始して決済し、変更検出が新規 / 決済をそれぞれ1回ずつ報告すること。

---

## 📚 関連項目

* [未決済注文](opened_orders.md)
* [注文履歴](orders_history.md)
* [未決済注文 ticket の stream](../5. Streaming_Methods/on_opened_orders_tickets.md)

* **戻る：** [注文と履歴 — 概要](Orders_History.Overview.md) · [MT4Account — 全体 overview](../MT4Account.Master.Overview.md)
