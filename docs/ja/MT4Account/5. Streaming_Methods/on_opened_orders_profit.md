# 未決済注文の損益 stream

> 未決済注文の損益を、指定した間隔でリアルタイムに受け取れます。各更新には口座情報も含まれます。

**API 情報：**

* **low-level API：** `MT4Account.on_opened_orders_profit(...)` (defined in `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersProfit(OnOpenedOrdersProfitRequest) -> stream of OnOpenedOrdersProfitReply`
* **Payload:** `OnOpenedOrdersProfitData`

## 💬 要点

* **概要：** `timer_period_milliseconds` ごとに、各未決済注文の現在の含み損益を返します。
* **利用する理由：** polling せずに含み損益をリアルタイムで取得し、リスク画面やtrailing／決済処理に利用できます。
* **利用する場面：** 損益の監視や利益目標に基づく自動処理に使います。`cancellation_event`を使って停止できるようにしてください。

---

## 🎯 用途

* 注文ごとのリアルタイム損益
* 通知間隔の設定
* 各更新に付随する口座情報

---

## メソッドの形式

```python
async def on_opened_orders_profit(
    self,
    timer_period_milliseconds: int = 1000,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message：**

```protobuf
message OnOpenedOrdersProfitRequest {
  int32 timer_period_milliseconds = 1;
}
```

**Payload message：**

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
  // ... index、comment、commission、expiration、magic_number、open_time、swap
}
```

---

## 🔽 入力

| 引数 | 型 | 説明 |
|-----------|------|-------------|
| `timer_period_milliseconds` | `int` | 更新間隔（ミリ秒）。既定値は 1000 です。 |
| `cancellation_event` | asyncio.Event, optional | set すると stream を停止します。 |

---

## ⬆️ 出力 — `OnOpenedOrdersProfitData`を返す非同期ジェネレーター

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | event group |
| `opened_orders_with_profit_updated` | `list[OnOpenedOrdersProfitOrderInfo]` | 含み損益を含む未決済注文 |

各`OnOpenedOrdersProfitOrderInfo`には、`ticket`、`symbol`、`order_profit`、`lots`、`open_price`、`stop_loss`、`take_profit`、`type`（`SUB_ORDER_OPERATION_TYPE`）が含まれます。

---

## 🧱 関連 enum（proto 定義）

### `MT4_SUB_ENUM_EVENT_GROUP_TYPE` — field `type`

| Constant | Value | 意味 |
|----------|-------|---------|
| `OrderProfit` | 0 | 損益更新 group |
| `OrderUpdate` | 1 | 注文状態の変化 |

### `SUB_ORDER_OPERATION_TYPE` — order `type`

| Constant | Value | 意味 |
|----------|-------|---------|
| `SUB_OP_BUY` | 0 | 成行BUY |
| `SUB_OP_SELL` | 1 | 成行SELL |
| `SUB_OP_BUYLIMIT` | 2 | Buy limit |
| `SUB_OP_SELLLIMIT` | 3 | Sell limit |
| `SUB_OP_BUYSTOP` | 4 | Buy stop |
| `SUB_OP_SELLSTOP` | 5 | Sell stop |

 > `subscriptions_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY`および
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderProfit`で参照します。

---

## 🧩 補足とヒント

* **損益を示すfieldは`profit`ではなく`order_profit`です。**
* **タイマーの間隔に合わせて更新されます。** tickとは別に`timer_period_milliseconds` ごとに通知されるため、価格が変化しない間もP/Lの更新を受け取れます。
* **[on_trade](on_trade.md)と同じoperation enumを使います。** 注文の`type`は`SUB_ORDER_OPERATION_TYPE`（`SUB_OP_*`）です。
* **市場が閉じていても動作します。** タイマーで現在の注文を再評価しますが、価格が変わらなければP/Lも変化しません。
* **必ず`cancellation_event` を渡し、停止時に`.set()` してください。** [gRPCストリーム管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)を参照してください。

---

## 🔗 使用例

### 1）注文ごとのリアルタイムP/L

```python
async def live_pnl(account):
    async for ev in account.on_opened_orders_profit():
        for o in ev.opened_orders_with_profit_updated:
            print(f"#{o.ticket} {o.symbol} 損益={o.order_profit:+.2f}")
```

### 2）含み損の合計を監視して通知

含み損益の合計が指定したlimitに達したら、ストリームを停止して通知します。

```python
import asyncio

async def floating_guard(account, max_loss: float = -100.0):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(timer_period_milliseconds=2000,
                                                    cancellation_event=cancel):
        total = sum(o.order_profit for o in ev.opened_orders_with_profit_updated)
        print(f"含み損益: {total:+.2f}")
        if total <= max_loss:
            print(f"[ALERT] 含み損益 {total:.2f} <= {max_loss} — リスクを下げてください")
            cancel.set()
            break
```

### 3）利益目標に達した注文を決済

stream を監視し、損益が目標に達したticketの注文を決済します。

```python
import asyncio

async def take_profit_at(account, ticket: int, target: float):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(cancellation_event=cancel):
        for o in ev.opened_orders_with_profit_updated:
            if o.ticket == ticket and o.order_profit >= target:
                await account.order_close_delete(order_ticket=ticket)
                print(f"#{ticket} が目標 {target:.2f} に到達 → 決済しました")
                cancel.set()
                return
```

---

## ⚠️ 注意点

* **field は `order_profit` です。** `profit` ではありません。取り違えると`AttributeError`の原因になります。
* **停止処理をしないとストリームが動き続けます。** `cancellation_event`に`.set()`してストリームを停止してください。
* **loop内での処理：** stream内で決済や変更を行えますが、各更新での処理は軽くしてください。
* **注文がない口座：** 未決済注文がない場合、`opened_orders_with_profit_updated`は空です。

---

## 🧪 確認項目

* **未決済注文がある場合：** 各更新にticketが含まれ、`order_profit`は価格に応じて変化すること。
* **合計値：** `order_profit`の合計がおおむね[account_summary](../1. Account_Information/account_summary.md)の`equity − balance`と一致すること。
* **正常停止：** `cancellation_event.set()`でloopが終了し、taskが残らないこと。

---

## 📚 関連項目

* [未決済注文ticketストリーム](on_opened_orders_tickets.md)
* [取引イベントストリーム](on_trade.md)
* [口座サマリー](../1. Account_Information/account_summary.md)
* [gRPCストリーム管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **戻る：** [ストリーミングメソッド — 概要](Streaming_Methods.Overview.md) · [MT4Account — 全体概要](../MT4Account.Master.Overview.md)
