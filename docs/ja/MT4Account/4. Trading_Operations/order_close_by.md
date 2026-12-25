# 反対注文で決済する

> 同じシンボルの反対注文を使って決済し、両建てポジションを1回の操作で相殺します。

**API 情報：**

* **low-level API：** `MT4Account.order_close_by(...)` （定義元：`package/MetaRpcMT4/mt4_account.py`）
* **gRPC service：** `mt4_term_api.TradingHelper`
* **RPC：** `OrderCloseBy(OrderCloseByRequest) -> OrderCloseByReply`
* **Payload：** `OrderCloseByData`

## 💬 要点

* **概要：** 同じシンボルの反対方向の注文を使い、2つの反対注文を相殺して決済します。
* **利用する理由：** 同一シンボルのBUYとSELLからなる両建てを、片側ずつ決済せず一度に解消できます。
* **利用する場面：** 1つのシンボルで反対方向の注文を保有し、それらを相殺したいときに使います。

---

## 🎯 用途

* 反対方向の2つの ticket を使って決済する
* 1回の call で両建てを相殺する
* 決済価格と損益を取得する

---

## method の形式

```python
async def order_close_by(
    self,
    ticket_to_close: int,
    opposite_ticket_closing_by: int,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message：**

```protobuf
message OrderCloseByRequest {
  int32 ticket_to_close = 1;
  int32 opposite_ticket_closing_by = 2;
}
```

**Payload message：**

```protobuf
message OrderCloseByData {
  double close_price = 1;
  double profit = 2;
  Timestamp close_time = 3;
  Timestamp close_time_utc = 4;
}
```

---

## 🔽 入力

| 引数 | 型 | 説明 |
|-----------|------|-------------|
| `ticket_to_close` | `int` | 決済する注文の ticket。 |
| `opposite_ticket_closing_by` | `int` | 決済に使う反対方向の注文ticket。 |
| `deadline` | datetime, optional | gRPC call の UTC 絶対 deadline。 |
| `cancellation_event` | asyncio.Event, optional | set すると request をキャンセルします。 |

---

## ⬆️ 出力 — `OrderCloseByData`

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `close_price` | `float` | close-byで決済が成立した価格 |
| `profit` | `float` | この操作で確定した損益 |
| `close_time` / `close_time_utc` | `datetime` | 決済時刻（server時刻／UTC） |

---

## 🧩 補足とヒント

* **同じシンボルで反対方向の注文が必要です。** 同じ instrument の BUY と SELL を close-by で相殺します。
* **ticketの役割に注意してください。** `ticket_to_close` は決済対象、`opposite_ticket_closing_by` は相殺に使う反対注文です。
* **brokerによって対応状況が異なります。** close-by と両建ての両方が許可されている必要があります。利用できない場合は`ApiExceptionMT4`が発生します。
* **代替方法：** close-by を利用できない場合は、[order_close_delete](order_close_delete.md)で各注文を個別に決済してください。
* **市場が open である必要があります。** session が閉じていると`ERR_MARKET_CLOSED`（132）が発生します。

---

## 🔗 使用例

### 1）反対注文を使って決済

```python
async def close_by(account, ticket: int, opposite: int):
    res = await account.order_close_by(ticket_to_close=ticket,
                                       opposite_ticket_closing_by=opposite)
    print(f"注文 #{ticket} を反対注文 #{opposite} で決済しました: 損益={res.profit:+.2f}、価格={res.close_price:.5f}")
    return res
```

### 2）指定シンボルの両建てを相殺

同じシンボルのBUY注文とSELL注文を探し、相殺して決済します。

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def net_hedge(account, symbol: str):
    data = await account.opened_orders()
    buys  = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_BUY]
    sells = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_SELL]
    if buys and sells:
        res = await account.order_close_by(ticket_to_close=buys[0].ticket,
                                            opposite_ticket_closing_by=sells[0].ticket)
        print(f"{symbol}の両建てを相殺: 損益={res.profit:+.2f}")
        return res
    print(f"{symbol} に反対注文の組み合わせがありません")
```

---

## ⚠️ 注意点

* **正しい反対注文の組み合わせが必要です。** 同じシンボルで反対方向の注文でなければ、call は拒否されます。
* **両建てが無効な場合があります。** 両建てまたはclose-byを許可しないbrokerでは`ApiExceptionMT4`が発生します。その場合は[order_close_delete](order_close_delete.md)を使ってください。
* **市場休場：** session が閉じていると`ERR_MARKET_CLOSED`（132）が発生します。
* **戻り値のcodeではなくexceptionです。** `try/except`で処理してください。

---

## 🧪 確認項目

* **正常系（市場open、両建て許可）：** 1つのシンボルでBUYとSELLをそれぞれ0.01 lot発注し、`order_close_by` を実行すると、両方のticket が [opened_orders](../2. Orders_History/opened_orders.md)から消えること。
* **非対応環境：** 両建て非対応のbrokerで、何もせず成功扱いになるのではなくexception が発生すること。
* **結果field：** 成功時に`close_price`と`close_time`が設定されること。

---

## 📚 関連項目

* [注文の送信](order_send.md)
* [注文の決済／削除](order_close_delete.md)
* [注文の変更](order_modify.md)

* **戻る：** [取引操作 — 概要](Trading_Operations.Overview.md) · [MT4Account — 全体概要](../MT4Account.Master.Overview.md)
