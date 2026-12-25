# 注文を決済または削除する

> 1回の call で、成行注文を全決済または一部決済するか、pending order を削除します。

**API 情報：**

* **low-level API：** `MT4Account.order_close_delete(...)` （`package/MetaRpcMT4/mt4_account.py`で定義）
* **gRPC service：** `mt4_term_api.TradingHelper`
* **RPC：** `OrderCloseDelete(OrderCloseDeleteRequest) -> OrderCloseDeleteReply`
* **Payload：** `OrderCloseDeleteData`

## 💬 要点

* **概要：** 約定済みの成行注文を全決済または一部決済するか、待機中の指値注文を削除します。server が注文 type に応じて処理を選びます。
* **利用する理由：** ポジションの決済、一部利確、指値注文の取消に使います。
* **利用する場面：** 利益確定や損切り、一部決済、注文の整理に使います。MT4Sugar の `close` / `close_all` / `cancel_pendings` もこの API を利用します。

---

## 🎯 用途

* 成行注文を全決済する
* 成行注文を一部決済する（`lots`を指定）
* 指値注文を削除する
* `mode`で実行された処理を確認する

---

## method の形式

```python
async def order_close_delete(
    self,
    order_ticket: int,
    lots: Optional[float] = None,
    closing_price: Optional[float] = None,
    slippage: Optional[int] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message：**

```protobuf
message OrderCloseDeleteRequest {
  int32 order_ticket = 1;
  double lots = 2;            // 一部決済する取引量。全決済では省略
  double closing_price = 3;   // 成行決済価格（省略可能）
  int32 slippage = 4;
}
```

**Payload message：**

```protobuf
message OrderCloseDeleteData {
  OrderCloseDeleteMode mode = 1;        // 実行された処理
  string history_order_comment = 2;
}
```

---

## 🔽 入力

| 引数 | 型 | 説明 |
|-----------|------|-------------|
| `order_ticket` | `int` | 決済または削除する注文のticket。 |
| `lots` | float, optional | 一部決済するロット数。全決済する場合は省略します。 |
| `closing_price` | float, optional | 成行注文の決済価格。 |
| `slippage` | int, optional | 最大slippage（points単位）。 |
| `deadline` | datetime, optional | gRPC call の UTC 絶対 deadline。 |
| `cancellation_event` | asyncio.Event, optional | set すると request をキャンセルします。 |

---

## ⬆️ 出力 — `OrderCloseDeleteData`

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `mode` | `OrderCloseDeleteMode` (`int`) | 成行注文を決済したか、指値注文を削除したか |
| `history_order_comment` | `str` | 履歴に記録された決済comment |

---

## 🧱 関連enum（proto定義）

### `OrderCloseDeleteMode` — field `mode`

| Constant | Value | 意味 |
|----------|-------|---------|
| `OCD_MARKET_ORDER` | 0 | 成行注文を決済 |
| `OCD_PENDING_ORDER` | 1 | 指値注文を削除 |

> `trading_helper_pb2.OrderCloseDeleteMode.OCD_MARKET_ORDER`のように参照します。

---

## 🧩 補足とヒント

* **1回の call で決済と削除の両方に対応します。** どちらの処理を行うかを自分で指定する必要はありません。server が注文 type に応じて処理し、`mode` で結果を返します。
* **一部決済：** 注文の取引量より小さい `lots` を渡します。残りは別の ticket として未決済のまま残ります。
* **指値注文の削除では`lots`は無視されます。** 指値注文全体が削除されます。
* **成行注文の決済には市場がopenである必要があります。** 週末など市場が閉じていると`ERR_MARKET_CLOSED`（132）が発生します。
* **複数注文の一括処理：** 1件ずつ繰り返す代わりに、MT4Sugarの`close_all`／`cancel_pendings`を使ってください。

---

## 🔗 使用例

### 1）注文を全決済

```python
async def close(account, ticket: int):
    res = await account.order_close_delete(order_ticket=ticket)
    kind = "決済" if res.mode == 0 else "削除"
    print(f"注文 #{ticket} を{kind}しました")
    return res
```

### 2）一部決済（段階的にポジションを減らす）

ポジションの半分を決済し、残りは保有します。

```python
async def close_half(account, ticket: int, lots: float):
    half = round(lots / 2, 2)
    await account.order_close_delete(order_ticket=ticket, lots=half)
    print(f"注文 #{ticket}: {half} lot を決済し、残りは保有中")
```

### 3）指定シンボルの注文をすべて決済

未決済注文を取得し、対象 symbol の ticket を順に決済します。

```python
async def close_symbol(account, symbol: str):
    data = await account.opened_orders()
    for o in data.order_infos:
        if o.symbol == symbol:
            try:
                await account.order_close_delete(order_ticket=o.ticket)
                print(f"注文 #{o.ticket} を決済しました")
            except Exception as e:
                print(f"注文 #{o.ticket} の決済に失敗しました: {e}")
```

---

## ⚠️ 注意点

* **市場休場：** session が閉じていると成行注文の決済で`ERR_MARKET_CLOSED`（132）が発生します。指値注文は通常削除できます。
* **一部決済の制限：** `lots`はシンボルのvolume stepに合わせ、注文の取引量以下にしてください。
* **戻り値のcodeではなくexceptionです。** 失敗時は`ApiExceptionMT4`が発生するため、`try/except`で処理してください。
* **決済済みの注文：** すでに存在しない ticket を決済しようとすると exception が発生します。後片付けの loop ではそのケースも処理してください。

---

## 🧪 確認項目

* **一連の処理（市場open）：** [order_send](order_send.md)で発注後、`order_close_delete`を実行すると`mode == OCD_MARKET_ORDER`となり、ticket が [opened_orders](../2. Orders_History/opened_orders.md)から消えること。
* **指値注文の削除：** 指値注文を発注して削除すると`mode == OCD_PENDING_ORDER`となること。
* **一部決済：** 0.02 lotのポジションを一部決済し、0.01 lot が未決済のまま残ること。

---

## 📚 関連項目

* [注文の送信](order_send.md)
* [注文の変更](order_modify.md)
* [反対注文による決済](order_close_by.md)

* **戻る：** [取引操作 — 概要](Trading_Operations.Overview.md) · [MT4Account — 全体概要](../MT4Account.Master.Overview.md)
