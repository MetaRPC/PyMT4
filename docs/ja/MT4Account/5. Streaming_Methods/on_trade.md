# 取引eventのストリーム

> 注文の新規作成、変更、削除などの取引eventをリアルタイムで受け取る非同期ストリームです。

**API 情報：**

* **low-level API：** `MT4Account.on_trade(...)` (defined in `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnTrade(OnTradeRequest) -> stream of OnTradeReply`
* **Payload:** `OnTradeData`

## 💬 要点

* **概要：** 注文が新規作成、変更、決済／削除されたときにeventを返す非同期ジェネレーターです。
* **利用する理由：** polling せずに注文の動きへすぐ対応できます（monitor、copier、dashboardなど）。
* **利用する場面：** 注文に関する event 駆動処理に使います。`cancellation_event`を使って停止できるようにしてください。

---

## 🎯 用途

* 注文の新規作成 / 更新 / 削除 event
* 注文ごとのoperation type（`SUB_OP_*`）
* eventグループ type（損益更新または注文更新）
* 各 event に付随する口座情報

---

## メソッドの形式

```python
async def on_trade(
    self,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message：**

```protobuf
message OnTradeRequest {}
```

**Payload message：**

```protobuf
message OnTradeData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  OnTadeEventData event_data = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnTadeEventData {
  repeated OnTradeOrderInfo new_orders = 1;
  repeated OnTradeUpdatedOrderInfo updated_orders = 2;   // previous / current をそれぞれ含む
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
  // ... index、is_history、comment、commission、magic_number、open_time、swap、close_price、close_time、account_login
}
```

---

## 🔽 入力

| 引数 | 型 | 説明 |
|-----------|------|-------------|
| `cancellation_event` | asyncio.Event, optional | このeventをsetするとストリームを停止します。 |

---

## ⬆️ 出力 — `OnTradeData`を返す非同期ジェネレーター

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | eventグループ（損益更新または注文更新） |
| `event_data.new_orders` | `list[OnTradeOrderInfo]` | 新規作成／発注された注文 |
| `event_data.updated_orders` | `list[OnTradeUpdatedOrderInfo]` | 更新された注文（`.previous`／`.current`） |
| `event_data.removed_orders` | `list[OnTradeOrderInfo]` | 決済／削除された注文 |
| `event_data.new_history_orders` | `list[OnTradeOrderInfo]` | 履歴に移動した注文 |

各 `OnTradeOrderInfo` には、`ticket`、`symbol`、`lots`、`open_price`、`stop_loss`、`take_profit`、`order_profit`、`type`（`SUB_ORDER_OPERATION_TYPE`）が含まれます。

---

## 🧱 関連 enum（proto 定義）

### `MT4_SUB_ENUM_EVENT_GROUP_TYPE` — field `type`

| Constant | Value | 意味 |
|----------|-------|---------|
| `OrderProfit` | 0 | 損益更新グループ |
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
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderUpdate`で参照します。

---

## 🧩 補足とヒント

* **event ごとに4種類の一覧があります。** `event_data` には`new_orders`、`updated_orders`、`removed_orders`、`new_history_orders`が含まれます。必要なものを処理してください。
* **更新前後の値が含まれます。** `updated_orders` の各 item には`.previous`と`.current`（どちらも`OnTradeOrderInfo`）があります。差分を比較すると SL / TP などの変更内容が分かります。
* **取引操作で使うenumとは別のorder operation enumです。** streamでは[order_send](../4. Trading_Operations/order_send.md)の`OC_OP_*`ではなく、`SUB_OP_*`（`SUB_ORDER_OPERATION_TYPE`）を使います。操作の種類は同じですがenumが異なります。
* **必ず`cancellation_event` を渡し、停止時に`.set()` してください。** [gRPCストリーム管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)を参照してください。
* **取引がなければeventも届きません。** しばらく動きがないと予想される場合はtimeoutを設定してください。

---

## 🔗 使用例

### 1）新規注文を記録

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
            print(f"[NEW] {LABEL.get(o.type,'?')} #{o.ticket} {o.symbol} @ {o.open_price:.5f}")
```

### 2）SL／TPの変更を監視

`previous`／`current`を比較し、変更された値を正確に記録します。

```python
async def watch_modifications(account):
    async for ev in account.on_trade():
        for upd in ev.event_data.updated_orders:
            cur, prev = upd.current, upd.previous
            if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                print(f"[変更] #{cur.ticket} {cur.symbol} "
                      f"SL {prev.stop_loss:.5f}→{cur.stop_loss:.5f} "
                      f"TP {prev.take_profit:.5f}→{cur.take_profit:.5f}")
```

### 3）決済時にcallbackを実行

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

## ⚠️ 注意点

* **enumの取り違え：** ここで使う注文operationは`OC_OP_*`ではなく`SUB_OP_*`です。混同してもすぐに気づけない不一致になる場合があります。
* **停止処理をしないとストリームが動き続けます。** 必ず`cancellation_event`に`.set()`してストリームを停止してください。
* **取引のない時間帯：** 取引がなければ event は届きません。無期限に待たずtimeoutを設定してください。
* **更新内容は前後を比較します。** 変更内容を決めつけず、`previous`と`current`を比較してください。

---

## 🧪 確認項目

* **市場open時：** 購読中に0.01 lotの注文を発注して決済すると、`new_orders`に続いて`removed_orders`に現れること。
* **変更：** 注文のSLを変更すると、`updated_orders`に前後で異なる`previous`／`current`が含まれること。
* **正常停止：** `cancellation_event.set()`で`async for`が終了し、taskが残らないこと。

---

## 📚 関連項目

* [シンボルtickストリーム](on_symbol_tick.md)
* [未決済注文損益ストリーム](on_opened_orders_profit.md)
* [注文の送信](../4. Trading_Operations/order_send.md)
* [gRPCストリーム管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **戻る：** [ストリーミングメソッド — 概要](Streaming_Methods.Overview.md) · [MT4Account — 全体概要](../MT4Account.Master.Overview.md)
